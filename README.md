# Změny v aplikaci Pilulka

Historie všech vydaných verzí, nejnovější nahoře. Stejný obsah je i v jednoduché HTML podobě
v [`CHANGELOG.html`](CHANGELOG.html).

Označení verze: `major.beta.alpha` + písmeno zralosti (`α` alpha, `β` beta, `γ` veřejná, `ω` vývoj)
+ `(RRMMDD + písmeno buildu v daný den)`. `versionCode` je číslo pro Android (musí růst).

## 0.0.4α(261218b) — 18. 12. 2026 — versionCode 5

**Opraveno**

- Stažení databáze léčiv SÚKL se po prvním spuštění, po ručním stisknutí i po 30 dnech spustí
  okamžitě přímo v aplikaci. Dřív ho jen plánoval WorkManager na pozadí, takže tlačítko
  „Aktualizovat“ zdánlivě nic nedělalo.
- Chyby stahování (DNS, spojení, timeout, SSL) se zobrazí výrazně červeně a tlačítko pro opakování
  se jmenuje **Zkusit stáhnout znovu**.
- Stahování už neblokuje hlavní vlákno (zámek chrání jen rychlé čtení a zápis stavu).
- WorkManager zůstává jen pro plánování 30denní aktualizace na pozadí.

**Přidáno**

- Viditelný progres stahování databáze: ukazatel průběhu a text
  `Stahování databáze léčiv… 2,34 / 9,78 MB (24 %)` v dialogu hledání, v Nastavení i v Dev menu.
- Stav databáze se jako „běžící“ označí hned při startu stahování (nejde ho spustit dvakrát).

**Technické**

- `MedDbStatus` rozšířen o `bytesRead` / `bytesTotal`; progres se hlásí po 16 KB nebo 250 ms.
- Ověřeno na emulátoru (Android 9, API 28): čistá instalace stáhla 11 906 léků, offline chyba
  i úspěšné opakování po obnovení sítě.

## 0.0.3α(261218a) — 18. 12. 2026 — versionCode 3 a 4

Vydáno ve dvou buildech (versionCode 3 a 4) se stejným označením verze – šlo o dvě části jednoho
rozděleného zadání.

**Přidáno**

- **Databáze léčiv SÚKL** (otevřená data DLP): po instalaci se sama stáhne a jednou za 30 dní se
  automaticky aktualizuje. Ruční aktualizaci lze vynutit nejdřív 7 dní po poslední úspěšné.
  V Nastavení je stav, datum stažení, počet léků (~11 900) a odpočet do další aktualizace
  (`24 dní, 7 hodin`, `<1 hodina`).
- V editoru léku tlačítko **Hledat v databázi léčiv SÚKL**: našeptá název, sílu a formu (dávkování
  si určuje uživatel sám); bez databáze nebo offline funguje ruční zadání dál.
- Oprávnění `INTERNET` a `ACCESS_NETWORK_STATE` (jen kvůli stahování SÚKL), WorkManager pro
  plánování aktualizace na pozadí. Aktualizované texty o soukromí.
- **Obnovit výchozí nastavení**: tlačítko v Nastavení (s potvrzením) vrátí eskalaci, odložení, zvuk,
  vibrace, reset hodin, jídelní pravidla i jazyk na výchozí hodnoty. Léky ani historii dávek
  nesmaže a budíky znovu naplánuje.
- **Více léků ve stejný čas**: dávky se stejným časem se sloučí do jednoho přesného buzení. Budík
  zvoní jednou, na obrazovce je první lék a „N dávky čekají“ / „Další v řadě: …“; každá dávka se
  potvrzuje (vzato / odloženo / vynecháno) zvlášť a notifikace ukazuje počet dalších dávek.
- Dev menu: test databáze (vynucené stažení, posun času, simulace odpočtu, smazání databáze).

**Opraveno**

- Aplikace už **nenahrazuje systémový budík**: místo `setAlarmClock()` používá
  `setExactAndAllowWhileIdle()` a oprávnění jen `SCHEDULE_EXACT_ALARM` (bez `USE_EXACT_ALARM`).
  Neobjevuje se jako další budík v hodinách ani v liště.
- Počítadlo odložení u testovacího budíku („zbývá 2×“) se nyní správně snižuje.

**Změněno**

- **Falešné hovory jsou dočasně vypnuté** (`FAKE_CALLS_ENABLED = false` v `AlarmState.kt`).
  Eskalace je zvonění → hlasitě → tvrdý režim; kód a nastavení zůstávají připravené pro pozdější
  zapnutí. Aplikace jen pošle notifikaci a spustí budík.
- **Nalačno** se řeší jen jídlo před lékem – co uživatel sní po něm, aplikace neřeší. Texty
  v Nastavení, na Dnes, na budíku, v editoru i v onboardingu jsou sjednocené.

## 0.0.2α(261217b) — 17. 12. 2026 — versionCode 2

**Přidáno**

- Okno přesného času **±3 minuty** (vedle ±15/30/60/120 min a „kdykoli během dne“).
- Výběr dávky z nabídky `1/4, 1/3, 1/2, 1, 2, 3…` a forma léku z nabídky (předplněná `tableta`);
  české skloňování („1/2 tablety“, „1 tableta“ apod.).
- **Dev menu** otevřené trojitým klepnutím na kartu verze v Nastavení: rychlý test budíku, start
  rovnou v které fázi (zvonění / hlasitě / falešný hovor / tvrdý režim), rychlá eskalace, obnovení
  výchozí eskalace, ukázkový lék, mazání historie, reset dat a přehled oprávnění.

**Změněno**

- Síla léku se vždy zobrazuje s jednotkou `mg` (u složitých jednotek ze SÚKL např. `0.75 mg/dáv`).
- V Nastavení je u verze jen `Pilulka 0.0.2α(261217b)` bez vysvětlivky.

## 0.0.1α(261217a) — 17. 12. 2026 — versionCode 1

První vydání.

**Přidáno**

- **Léky**: název, síla, dávka, forma, poznámka, barva, libovolný počet časů, dny v týdnu, přesné
  okno ±15/30/60/120 min (nebo kdykoli během dne) a pravidlo nalačno / s jídlem / kdykoli.
- **Dnes**: přehled dnešních dávek podle dávkového dne (začíná v `resetHour`, výchozí 04:00),
  přepínač „vzato“ se každý den sám resetuje, tlačítko „Snědla jsem“ a hlídání nalačno (výchozí
  2 h), varování před potvrzením dávky.
- **Neodbytný budík**: přesné budíky, celoobrazovková obrazovka přes zamčený displej, notifikace
  s akcemi, zvonění a vibrace, postupná eskalace zvonění → hlasitěji → falešný hovor → tvrdý režim,
  odložení max 2× o 5 min (v tvrdém režimu jen podržením).
- **Historie dávek** (vzato / vynecháno / odloženo), uchovává se 180 dní.
- **Nastavení**: čeština / angličtina, eskalace, odložení, zvuk, vibrace, reset hodin, jídelní
  pravidla, přehled oprávnění a tlačítko „Otestovat budík“.
- Bez internetu, bez reklam a bez telemetrie.
