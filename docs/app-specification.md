# Agency Flow — Hogyan működik az app?

> Ez a dokumentum leírja, mit csinál az Agency Flow, képernyőről képernyőre. Úgy olvasd, mintha valaki végigvezetne az appon és elmagyarázná, mire való minden. Az adatmodell szekciók a fejlesztőknek szólnak — ha csak a működést akarod érteni, azokat átugorhatod.

---

## Mi ez az egész?

Egy kis webügynökség (2-5 fő) belső eszköze. Arra való, hogy:

- **Nyomon kövesd** ki min dolgozik
- **Mérd az időt** amit a csapat az ügyfeleknek dolgozik
- **Készíts számlákat** a ledolgozott idő alapján

Két típusú felhasználó van:

- **Admin** — mindent lát, mindent kezel (ügyfelek, projektek, árak, számlák)
- **Csapattag (Member)** — csak a saját feladatait látja, időt logolhat, kommentelhet. Árakról, számlákról semmit nem tud.

---

## Képernyők egy pillantásra

| Képernyő | Egy mondatban |
|----------|---------------|
| **Feladatok** | A fő munkaterület — itt látod, min kell dolgozni, itt indítod a stoppert, és itt követed a haladást. |
| **Ügyfelek** | Az ügyfeleid nyilvántartása — kit szolgálsz ki, milyen pénznemben, és milyen elérhetőségekkel. |
| **Projektek** | A számlázás alapja — itt határozod meg, hogy egy ügyfélnek milyen modellben dolgozol (fix ár, havi keret, vagy óradíjas). |
| **Riportok & Számlázás** | Az elkészült munkát itt nézed át, szerkeszted, és alakítod számlává. |
| **Időmérés** | Stopperrel valós időben méred, vagy utólag kézzel beírod, mennyit dolgoztál egy feladaton. |
| **Timesheets** | A saját logolt időd heti áttekintése — hol ment el az időd. *(Még nem kész.)* |
| **Beállítások** | Munkakategóriák, ügynökségi adatok a számlákhoz, alapértelmezett díjak. |
| **Keresés (⌘K)** | Gyorskereső bárhonnan — feladatot, ügyfelet, projektet találsz meg egy billentyűnyomással. |


## Kapcsolatok áttekintése

```
Ügyfél
├── Projektek (1:N)
│   ├── Feladatok (1:N)
│   │   ├── Alfeladatok (1:N, max 1 szint)
│   │   ├── Időbejegyzések (1:N)
│   │   ├── Kommentek (1:N)
│   │   ├── Csatolmányok (1:N, max 20)
│   │   └── Tevékenységnapló (1:N)
│   ├── Retainer időszakok (1:N, csak retainer)
│   └── Kategória becslések (1:N, csak fixed)
├── Riportok / Számlák (1:N)

Felhasználó
├── Időbejegyzések (1:N)
├── Értesítések (1:N)
├── Mentett nézetek (1:N)
├── Mai sorrend (1:1)
└── Stopper állapot (timerTaskId + timerStartedAt)

Munkakategóriák (globális)
└── Használja: feladatok, projekt árazás, becslések, alapértelmezett hozzárendelések

Workspace beállítások (egyetlen rekord)
└── Ügynökség arculat, alapértelmezett díjak

---

## Feladatok (Tasks)

**Mire való?** Ez a fő munkaterület. Ide kerül minden, amin dolgozni kell. A csapat itt látja, mit kell csinálni, és innen indítja az időmérést is. Admin az összes feladatot látja, csapattag csak a hozzárendelteket.

### Mit látsz a képernyőn?

Egy táblázat az összes feladattal. Fölötte tab-ok szűrnek: **Active** (nyitottak), **All** (minden), **Today** (mai napra kitűzöttek), **Review** (ellenőrzésre váró), **Stuck** (elakadt), **Done** (kész). Minden tab mellett szám mutatja, hány feladat van benne.

Van egy szűrő panel is (összecsukható), ahol szűrhetsz ügyfélre, projektre, személyre, kategóriára, dátum tartományra — és ezeket kombinálhatod is. "Clear all" gombbal mindent törölhetsz. Ha gyakran használsz egy szűrőkombinációt, elmentheted névvel ("Acme design feladatok"), és legközelebb a sidebar-ból egy kattintással betöltöd. A mentett nézetek CRUD-olhatók (létrehozás, átnevezés, törlés).

A feladatokat csoportosíthatod: ügyfél, projekt, személy, státusz vagy kategória szerint. A kereső a cím alapján szűr (case-insensitive). 50 feladat jelenik meg oldalanként, "Load More" gombbal tölthetsz be többet.

### Mit csinálhatsz?

**Feladat létrehozása** — Közvetlenül a táblázatban írod be a címet (kötelező), és kész. Mobilon egy FAB (lebegő) gombbal. A feladat automatikusan "inbox" státuszba kerül, billable=true, assignees üres. Később hozzárendelhetsz projektet, személyeket, határidőt, kategóriát (Design, Dev, stb.), becsült időt.

**Feladat részletei** — Rákattintva megnyílik egy dialógus 4 fülön:
- **Áttekintés** — metaadatok + leírás (rich text szerkesztő, auto-mentés 1mp debounce-szal) + alfeladatok + időmérő szekció
- **Idő** — eddig logolt idő listája + kézi időbevitel form
- **Kommentek** — beszélgetés a feladatról, @megemlítéssel értesítés küldhető
- **Csatolmányok** — fájlok feltöltése (drag-drop vagy kattintás)

**Alfeladatok** — Egy feladaton belül létrehozhatsz részfeladatokat (max 1 szint mély, tehát alfeladatnak nem lehet al-alfeladata). Automatikusan öröklik a szülő projektjét. Sorrendezhetők fel/le nyilakkal. Hiába jelölöd készre az összeset, a fő feladat nem záródik le magától — azt külön kell. Haladás: "2/5 done" progress bar. Az alfeladatok nem jelennek meg a fő feladatlistában (kivéve a Today nézetet).

**Inline szerkesztés** — A táblázatban közvetlenül szerkesztheted: cím, hozzárendelt személyek, munkakategória, becslés, billable kapcsoló, határidő.

**Státuszok** — 6 lehetséges: `inbox` → `today` → `next_up` → `admin_review` → `stuck` → `done`. Szabadon váltogathatók bármelyikből bármelyikbe, egyetlen kivétellel: **csapattag nem jelölhet semmit "done"-nak** — azt csak admin teheti. Ha valami "stuck" állapotban van, piros jelzés jelenik meg a tab bar-ban.

**Duplikálás** — Új feladat inbox státuszban. Másolja: cím, leírás, projekt, személyek, kategória, becslés, billable. **Nem** másolja: alfeladatok, kommentek, csatolmányok, időbejegyzések.

**Tömeges műveletek** — Kijelölhetsz max 50 feladatot és egyszerre váltasz státuszt (done csak admin!), rendelsz hozzá személyt, vagy archivólod őket (kaszkádol az alfeladatokra).

**Auto-assign javaslat** — Ha van a projekten beállított alapértelmezett személy az adott kategóriához, az app felajánlja. Ha nincs projekt szintű, a globális kategória default-ot veszi. Ez csak javaslat, nem automatikus hozzárendelés.

### Fontos szabályok

- **Projekt nélküli feladatra nem mérhetsz időt.** Ha el akarod indítani a stoppert, előbb rendelj hozzá projektet. A timer gomb is tiltott ilyenkor.
- **Ha már van logolt idő egy feladaton, nem viheted át másik projektbe.** Lock ikon jelzi. Ez azért van, mert az idő a régi projekthez tartozik — összekeveredne a számlázás.
- **Számlázott feladat zárolva van** — nem szerkeszthető, nem logolhatsz rá több időt, stoppert sem indíthatsz.
- **Archivált feladat (soft delete)** — nem törlődik, csak eltűnik a listából. Az archiválás kaszkádol: a szülő archiválása az összes alfeladatot is archiválja. Futó stoppereket automatikusan leállítja és létrehozza az időbejegyzést. Visszaállítás a UI-ból nem elérhető.
- **Törlés (hard delete, csak admin)** — tényleg mindent töröl: időbejegyzések, kommentek, csatolmányok, tevékenységnapló, alfeladatok. Ha van rajta idő, az app inkább archiválást javasol.

### Adatmodell — tasks tábla

| Mező | Leírás |
|------|--------|
| `title` | Kötelező, nem lehet üres |
| `description` | Opcionális rich text (Tiptap JSON), auto-mentés 1mp debounce |
| `status` | `inbox` · `today` · `next_up` · `admin_review` · `stuck` · `done` |
| `projectId` | Opcionális hivatkozás projektre (és azon keresztül ügyfélre) |
| `assigneeIds` | Tömb — több személy is rendelhető |
| `workCategoryId` | Opcionális (Design, Dev, Copywriting, PM, Testing stb.) |
| `estimate` | Opcionális, egész percben tárolva, HH:MM:SS formátumban megjelenítve |
| `billable` | Boolean, alapértelmezett: true |
| `dueDate` | Opcionális, YYYY-MM-DD. Ha lejárt = piros "Overdue" jelzés |
| `parentTaskId` | Alfeladat hivatkozás (max 1 szint mélység) |
| `isArchived` | Soft delete flag |
| `invoicedInReportId` | Melyik riportban lett számlázva (jelenlétével lock-olja a feladatot) |
| `sortOrder` | Alfeladatok sorrendje |


## Tevékenységnapló (Activity Log)

**Mire való?** Minden fontos változás naplózódik a feladaton, hogy utólag visszakereshető legyen, ki mit csinált és mikor.

### Naplózott események
- Stopper indítás/leállítás (időtartammal)
- Időbejegyzés hozzáadás/szerkesztés/törlés
- Komment hozzáadás/törlés
- Fájl feltöltés/törlés
- Státusz változtatás
- Hozzárendelés módosítás
- Projekt módosítás
- Leírás szerkesztés

### Megjelenítés
- **Feladat listában**: az utolsó tevékenység látszik (személy monogramja + cselekvés + "X perce")
- **Feladat részleteiben**: a teljes napló olvasható, 50 bejegyzés oldalanként (paginated)

### Adatmodell — activityLogEntries tábla

| Mező | Leírás |
|------|--------|
| `taskId` | FK |
| `userId` | FK — ki végezte |
| `action` | Emberi nyelven olvasható szöveg (pl. "stopped timer (45m)") |
| `metadata` | Opcionális key-value párok (extra részletek) |

## Kommentek (Comments)

**Mire való?** Feladatokhoz fűzhetsz szöveges megjegyzéseket, és @megemlíthetsz kollégákat, akik értesítést kapnak.

### Mit csinálhatsz?

- **Rich text szerkesztő** (Tiptap) — formázható szöveg, nem plain text
- **@megemlítés** — felhasználó kiválasztás, a megemlített személy értesítést kap (saját magadat megemlítve nem kapsz értesítést)
- **Törlés** — saját kommentet bárki törölheti, mások kommentjét csak admin
- **Jogosultság** — csapattag csak olyan feladatnál kommentelhet, amihez hozzá van rendelve

### Adatmodell — comments tábla

| Mező | Leírás |
|------|--------|
| `taskId` | FK |
| `userId` | FK — szerző |
| `content` | Tiptap JSON (rich text mention node-okkal) |
| `mentionedUserIds` | Megemlített felhasználók ID-i (tömb) |

---

## Csatolmányok (Attachments)

**Mire való?** Feladatokhoz fájlokat csatolhatsz — képeket, PDF-eket, Office dokumentumokat (Word, Excel, PowerPoint). Drag-and-drop vagy fájlválasztóval töltheted fel, letöltheted, és a feltöltő vagy admin törölheti.

### Korlátok
- Max **10 MB** / fájl
- Max **20 fájl** / feladat
- Engedélyezett típusok: képek, PDF, Office dokumentumok

### Adatmodell — attachments tábla

| Mező | Leírás |
|------|--------|
| `taskId` | FK |
| `storageId` | Fájl storage referencia |
| `fileName` | Eredeti fájlnév |
| `mimeType` | MIME típus |
| `size` | Méret byte-ban |
| `uploadedBy` | FK — feltöltő |

---



---

## Ügyfelek (Clients)

**Mire való?** Itt tartod nyilván, kinek dolgozol. Minden ügyfélhez projektek tartoznak, a projektekhez feladatok, a feladatokra idő naplózódik. **Csak admin látja.**

### Mit látsz?

Egy lista az ügyfelekről: név, pénznem, hány aktív projektjük van, és mennyit dolgoztak nekik ebben a hónapban (az aktuális naptári hónap összes időbejegyzése).

Egy ügyfélre kattintva a részletes nézet nyílik meg:
- Fejlécben a név + pénznem badge.
- Az összes ügyféladat: cégnév, adószám, cím, kapcsolattartó neve, e-mail címe. A cég logója. Egyedi megjegyzések. Ajánlatok. Szerződések.

**Aktív projektek**: Listaszerűen bemutatjuk az összes projektjét. Minden projekt sorban: név, számlázási típus (Fixed/Retainer/T&M), adott hónapban összmért idő, last activity (mikor volt utoljára mért feladat ehhez a projekthez).

### Mit csinálhatsz?

**Új ügyfél létrehozása** — Modal form. Kötelező: név és pénznem (EUR, USD, HUF, GBP — automatikusan nagybetűs). Opcionális: kapcsolattartó neve, e-mailcím, telefon, számlázási cím, adószám, cég logója, megjegyzés.

**Szerkesztés** — Minden mező módosítható, egy kivétellel: **ha már van projektje az ügyfélnek, a pénznem nem változtatható.** A UI "Locked (has projects)" üzenetet mutat. Ez azért van, mert a projektek és számlák öröklik az ügyfél pénznemét, és utólag átváltani káoszt okozna.

**Archiválás** — Az ügyfél és az **összes** projektje, feladatai archiválódnak (kaszkád). Futó stopperek automatikusan leállnak, időbejegyzés létrejön. **5 másodpercig visszavonható** ("Undo" gomb). A tényleges mutation csak az 5mp letelte után hajtódik végre. Ha a hálózat hibázik, automatikusan visszaáll.

**Törlés (hard delete)** — **Blokkolt, ha bármely projektben van időbejegyzés** → "Cannot delete: archive instead". Ha nincs idő: kaszkád törlés (kommentek, csatolmányok, tevékenységnapló, feladatok, projektek, riportok, ügyfél). AlertDialog megerősítés szükséges.

### Adatmodell — clients tábla

| Mező | Leírás |
|------|--------|
| `name` | Kötelező, trimmed (szóközök levágva) |
| `contactName` | Opcionális kapcsolattartó neve |
| `contactEmail` | Opcionális email |
| `contactPhone` | Opcionális telefon |
| `currency` | Kötelező: EUR, USD, HUF, GBP. Uppercase |
| `billingAddress` | Opcionális, többsoros szöveg |
| `taxId` | Opcionális (pl. HU12345678) |
| `isArchived` | Soft delete flag |

---

## Projektek (Projects)

**Mire való?** A projekt az, ami összeköti a feladatokat a számlázással. Minden projekt egy ügyfélhez tartozik, és a típusa határozza meg, hogyan lesz számlázva. **Csak admin kezeli**, a csapattagok csak a projekt nevét látják a feladatoknál.

### Három típus — melyik mire jó?

#### Fixed (Fix áras)
Amikor előre megbeszéled az ügyféllel, hogy "ez a munka ennyibe fog kerülni." Kategóriánként (Design, Dev, stb.) megbecsülöd az órákat, megadod a belső költség óradíjat és az ügyfél felé számlázási óradíjat. Az app mutatja a budget kihasználtságot százalékban (actual / estimated), és egy health státuszt: **on_track** (<80%), **at_risk** (80-100%), **over_budget** (>100%). **Ebből soha nem lesz számla** — csak nyomon követed, hogyan alakul a budget.

#### Retainer (Havi keret)
Amikor az ügyfél havonta fizet egy fix összeget, amiért cserébe kap mondjuk havi 10 óra munkát. Ha többet dolgozol neki, a túllépést (overage) külön számlázod egy óradíjjal (`overageRate`). A retainer lehet "active" vagy "inactive" (szüneteltethető, de nem törölt — az adatok megmaradnak).

A retainernek **két üzemmódja** van:

**Rollover (gördülő keret)** — Az órák 3 hónapos ciklusokban gördülnek. Ha egy hónapban kevesebbet dolgoztál, a maradék átvihető a következő hónapra. Ha többet, az mínuszból indul a következő hónap. A lényeg: **csak a ciklus végén (3. hónap) van elszámolás.** Ha a 3 hónap alatt összesen túllépted a keretet, a túllépés számlázható. Ha maradt fel nem használt óra, az elvész — nem vihető a következő ciklusba.

**Nem rollover (havi elszámolás)** — Minden hónap önálló. Nincs átvitel, nincs ciklus. Ha egy hónapban túllépted a keretet, az azonnal számlázható. Ha nem használtad ki, az elvész. Egyszerűbb modell, havonta tiszta lap.

#### T&M (Time & Materials)
A legegyszerűbb: minden ledolgozott óra számlázható. Kétféle árazás: egyetlen flat rate (`hourlyRate`), vagy kategóriánkénti külön díjak (`tmCategoryRates`, pl. Design 60€/h, Dev 80€/h). Nincs budget, nincs limit. A `lastInvoicedAt` mező jelzi, meddig lett kiszámlázva — az azóta logolt idő jelenik meg a billing queue-ban.

### A projekt létrehozása után a típus nem változtatható.

Ez szándékos — ha Fixed-ből Retainer-t csinálnál, az egész korábbi elszámolás összeomlana.

### Retainer — hogyan működik a havi keret?

Ez a legbonyolultabb rész, szóval itt egy konkrét példa:

> **Ügyfél**: Greenfield Organics
> **Havi keret**: 10 óra (`includedHoursPerMonth`)
> **Túllépési óradíj**: 95 €/óra (`overageRate`)
> **Ciklus**: Január – Március (3 hónap, `CYCLE_LENGTH=3` hardcoded)

A ciklus a projekt `startDate`-jétől számítva 3 hónapos egység. A `cycleBudget` = `includedHoursPerMonth` × 3 (pl. 10h × 3 = 30h).

**Hónapról hónapra balance láncolás** (`rolloverEnabled=true`):

**Január**: 12 órát dolgoztál, pedig 10 volt a keret. `endBalance = 0 + 10 - 12 = -2`. 2 óra mínuszban vagy — de ez még nem számla, mert a ciklus még tart.

**Február**: 12 órát dolgoztál megint. A hónap elején már -2 órával indultál (`startBalance = -2`), szóval az elérhető keret csak 8 óra volt (`-2 + 10 = 8`). `endBalance = 8 - 12 = -4`. Piros "−04:00 deficit" jelzés jelenik meg — de ez még mindig nem számla.

**Március** (ciklus vége): Újabb 12 óra. `startBalance = -4`, `available = -4 + 10 = 6`, `endBalance = 6 - 12 = -6`. A 3 hónap alatt összesen 36 órát dolgoztál, a keret 30 óra volt. **6 óra túllépés → 570 €-s számla** az overageRate-tel. Piros "+06:00 due" jelzés.

Ha a ciklus végén pluszban vagy (kevesebbet dolgoztál), az a maradék elvész (forfeited) — sárga "Unused: XX:XX" jelzés.

**`rolloverEnabled=false` esetén**: Minden hónap önálló. `startBalance` mindig 0. Nincs cikluson belüli átvitel. Overage havonta számolódik külön.

**Deficit**: Mid-cycle negatív balance. Ez nem billable még — csak jelzi, hogy eddig többet dolgoztak a budget-nél, de a ciklus még nem zárt le.

### Mit látsz a retainer projekt részleteinél?

**Header** — Projekt név + `Retainer` badge + `Active`/`Inactive` badge. Subtitle: "{ügyfél} · {pénznem} · {havi keret}/mo · 3-month rollover · {ciklus tartomány}"

**Ciklus áttekintő (Cycle Overview)** — Összefoglaló card a teljes aktuális ciklusról:
- **Hours Used**: dolgozott / cycleBudget, donut chart százalékkal (pl. "120% · 36:00 of 30:00 budget")
- **Over Budget**: túllépés percekben (pl. "+06:00 · 120% utilization")
- **Overage Due**: túllépés × overageRate (pl. "570,00 € · 06:00 × 95,00 €/h")
- Progress bar: vizuális sáv, piros a budget fölötti résznél
- Footer: "{ciklushossz} months · {cycleBudget} budget · {összesen dolgozott} used"
- Position: "3 of 3" (hányadik hónap a ciklusban)

**Overage Invoice Banner** — Ha a ciklus lezárt ÉS van túllépés: sárga/narancs banner "Overage invoice — {összeg} due" + `ACTION NEEDED` badge + "Create invoice" gomb (report-ot generál és a report detail page-re navigál).

**Havi bontás (Monthly Breakdown)** — Minden hónap egy összecsukható sor:
- Header: hónap neve, zöld dot ha ciklus vége, dolgozott/keret (pl. "12:00 / 10:00"), státusz tag (rollover/deficit/due/unused), másolás ikon
- Kinyitva: feladatlista (dátum, cím, kategória badge, időtartam). "Log entry" link alul (manuális idő hozzáadás). Footer: "{N} entries · {M} tasks · Total {összperc}"

**Ciklus végi elszámolás card** — A 3. hónap tartalmánál egy kiemelt card: ha túllépés, az invoice sor összege; ha maradt, "unused — forfeited at cycle end."

**Kategória szűrő** — "All time" dropdown, szűrhető egyetlen kategóriára. Ha szűrsz, a havi bontás csak az adott kategória feladatait mutatja, de a Cycle Overview mindig a teljes adatot mutatja.

### Mit csinálhatsz?

**Projekt szerkesztése**:
- **Fixed**: kategóriánkénti becslés grid (órák, költség/óra, ár/óra)
- **Retainer**: havi órakeret, overageRate, startDate, rollover toggle
- **T&M**: egy flat rate vagy per-category rates

**Szerkesztés** — Név, árak, rollover beállítás módosítható. **billingType NEM módosítható létrehozás után.**

**Retainer szüneteltetés** — Active ↔ Inactive váltás. Ez nem archiválás, csak szünet — a korábbi adatok megmaradnak.

**Archiválás** — Kaszkádol a projekt összes feladatára. Futó stopperek automatikusan leállnak.

**Alapértelmezett hozzárendelések (Default Assignees)** — Projekten belül kategóriánként beállíthatod, ki legyen a default assignee (pl. "Design feladatokra mindig X kolléga"). Felülírja a globális kategória beállítást. Feladat létrehozásnál javaslatként jelenik meg.

### Retainer háttér logika

- **Periods**: Havonta lazy-created marker rekordok. Nincs cached computed érték — a balance mindig frissen számolódik az összes időbejegyzésből.
- **Computation flow**: (1) összes timeEntry a projekt feladataiból → (2) hónapokra csoportosítás → (3) startDate-tól balance láncolás → (4) ciklus határok a startDate + CYCLE_LENGTH alapján.
- **Rollover változtatás**: Ha az admin módosítja a rolloverEnabled-et, az **összes** historical balance újraszámolódik (confirmation dialog).
- **Auto riport generálás**: Cron job minden hónap 1-jén 06:00 UTC-kor létrehozza az előző havi riportot (status=report, nincs számlaszám). Ez megjelenik majd számlázandó riportként a projekt oldalon is és a riportokon belül is.

### Projektek lista nézet

Szűrők: ügyfél, típus (Fixed/Retainer/T&M), "show archived" toggle. Card nézet (3 oszlopos grid). Minden kártyán: típus, utolsó aktivitás dátuma, health státusz, típusfüggő metrikák.

### Adatmodell — projects tábla

| Mező | Leírás |
|------|--------|
| `clientId` | Kötelező (ügyfél pénznemét örökli) |
| `name` | Kötelező |
| `billingType` | `fixed` / `retainer` / `t_and_m` — létrehozás után NEM módosítható |
| `isArchived` | Soft delete flag |
| `retainerStatus` | `"active"` / `"inactive"` (csak retainer) |
| `includedHoursPerMonth` | Percben (csak retainer) |
| `overageRate` | Óránkénti túllépési ár (csak retainer) |
| `startDate` | Ciklus indulása YYYY-MM-DD (csak retainer, default: hónap 1.) |
| `rolloverEnabled` | Boolean (csak retainer, default: true) |
| `hourlyRate` | Flat rate (csak T&M) |
| `tmCategoryRates` | [{workCategoryId, rate}] tömb (csak T&M) |
| `lastInvoicedAt` | YYYY-MM-DD (csak T&M) |
| `defaultAssignees` | [{workCategoryId, userId}] tömb |

### Kapcsolódó táblák

**projectCategoryEstimates** (csak Fixed projekteknél):

| Mező | Leírás |
|------|--------|
| `projectId` | FK |
| `workCategoryId` | FK |
| `estimatedMinutes` | Becsült idő percben |
| `internalCostRate` | Belső költség/óra (opcionális) |
| `clientBillingRate` | Ügyfél felé számlázási óradíj (opcionális) |

**retainerPeriods** (csak Retainer projekteknél):

| Mező | Leírás |
|------|--------|
| `projectId` | FK |
| `periodStart` | YYYY-MM-DD |
| `periodEnd` | YYYY-MM-DD |

> Balance mindig frissen számolva az időbejegyzésekből, nincs cache.

---

## Riportok és Számlázás (Reports & Billing)

**Mire való?** Itt készíted el a számlákat. Az app összegyűjti a ledolgozott időt, te átnézed, szerkeszted ha kell, majd "Generate Invoice"-t nyomsz. **Csak admin.**

### A riport életciklusa — 3 állapot

```
report (szerkeszthető) ──→ invoiced (befagyasztva) ──→ paid (végleges)
```

- **report** — Frissen létrehozott, szerkeszthető. Feladatok kizárhatók/visszavonhatók, órák és címek felülírhatók (a riportban, nem az eredeti feladaton), extra sorok adhatók hozzá, belső jegyzet írható.
- **invoiced** — Befagyasztott pillanatkép. Számlaszám kiosztva. Az adatok JSON blob-ba mentve (immutable). Az időbejegyzések megjelölve (`invoicedInReportId`). Szerkesztés nem lehetséges.
- **paid** — Végleges állapot a "Mark Paid" után. Read-only.

### Hogyan működik a számlázás lépésről lépésre?

**1. Billing Queue** — Megmutatja, hol van kiszámlázatlan munka. Ügyfelenként csoportosítva, összeg szerint rendezve látod a projekteket, ahol van mit számlázni. Retainer-nél: hónap, túllépés összeg, ciklus pozíció. T&M-nél: kiszámlázatlan idő, kalkulált összeg. Egy kattintással generálsz riportot és a részletes nézetbe navigálsz.

**2. Riport szerkesztése** (csak `report` státuszban) — Az app összegyűjtötte az adott időszak összes kiszámlázatlan időbejegyzését. Átnézed, és ha kell:
- **Feladat kizárása/visszavétel** — Toggle per feladat
- **Órák/cím felülírás** — A riportban módosítod, nem az eredeti feladaton (override)
- **Extra sorok hozzáadása** — Pl. alvállalkozó munkája, korrekció (add/remove/edit)
- **Belső jegyzet** — Admin internal note, debounced mentés

Ha ugyanarra az időszakra már létezik riport, az app a meglévőt adja vissza (deduplication).

**3. Generate Invoice** (report → invoiced) — Mi történik:
1. Az adatok újraszámolódnak
2. Befagyasztás JSON blob-ba (immutable pillanatkép)
3. **Számlaszám kiosztás**: `PREFIX-YEAR-SEQ` formátum (pl. `ACME-2026-001`)
   - Prefix: ügyfél név első 4 alfanumerikus karaktere, nagybetűs, ékezet nélkül
   - Sorszám: az adott prefix-year kombóra szekvenciális (001, 002, ...)
4. Időbejegyzések stamp-elése `invoicedInReportId`-vel (dupla számlázás megelőzés)
5. Feladatok is stamp-elődnek, ha az összes bejegyzésük az adott időszakban kiszámlázva
6. **Futó stopperek leállnak** a számlázott feladatokon

**4. Mark Paid** (invoiced → paid) — Amikor az ügyfél fizetett. T&M projekteknél frissíti a `lastInvoicedAt`-ot. A statusHistory-be bejegyzés kerül.

**Visszaállítás** (invoiced → report) — Ha hibáztál: a "Revert to Report" eltávolítja az `invoicedInReportId` stamp-et az időbejegyzésekről, törli a JSON blob-ot, és a riport újra szerkeszthető.

**Törlés** — Csak `report` státuszú riportnál lehetséges.

**Tömeges műveletek** — Bulk Mark Paid (invoiced-ek), Bulk Revert (invoiced-ek), Bulk Delete (report-ok).

### Mit számlázhatsz típusonként?

- **Retainer** — Csak a túllépést (overage), és csak **lezárt** hónapokra (az aktuális hónap soha). Csak ha overageMinutes > 0. Ha rollover van: csak a ciklus végén (3. hónap). Összeg = overageMinutes × overageRate.
- **T&M** — Minden kiszámlázatlan időt. Összeg = billableMinutes × (kategória rate vagy flat hourlyRate). Több date range támogatott (today, last 30 days, custom).
- **Fixed** — **Soha nem lesz számla.** Csak tájékoztató riport (estimated vs. actual per category). Informational.

### Elavulás jelzés (Stale detection)

Ha a riport `generatedAt` időpontja óta új időbejegyzés keletkezett, "Stale" jelzés jelenik meg. Egy "Regenerate" gombbal frissítheted az adatokat.

### PDF generálás

A befagyasztott adatokból (invoiced/paid) PDF készíthető. Tartalmazza: ügynökség branding (logó, név, cím, adószám), ügyfél számlázási adatok, számlaszám. Típusfüggő elrendezés.

### Adatmodell — timesheets tábla

| Mező | Leírás |
|------|--------|
| `clientId` | FK |
| `projectId` | FK |
| `reportType` | `retainer` / `t_and_m` / `fixed` |
| `periodStart` | YYYY-MM-DD |
| `periodEnd` | YYYY-MM-DD |
| `status` | `report` / `invoiced` / `paid` |
| `generatedAt` | Timestamp |
| `data` | Befagyasztott JSON blob (invoiced/paid státuszban) |
| `draftOverrides` | Óra/cím felülírások (szerkeszthető státuszban) |
| `excludedTaskIds` | Kizárt feladat ID-k tömbje |
| `manualLines` | [{id, workCategoryId, title, description, minutes}] extra sorok |
| `notes` | Admin belső jegyzet |
| `statementNumber` | PREFIX-YEAR-SEQ (pl. ACME-2026-001) |
| `statusHistory` | Állapotváltás napló |
| `invoiceGeneratedAt` | Számla generálás időbélyeg |

---

## Időmérés (Timer & Time Entries)

**Mire való?** Kétféleképpen rögzítheted az időt: **stopperrel** (valós időben méred) vagy **kézi bevitellel** (utólag írod be). Minden időbejegyzés egy feladathoz kötődik, ami projekten keresztül az ügyfélhez tartozik.

### Stopper

**Server-side state** — A stopper állapota a szerveren tárolódik (a `users` táblában: `timerTaskId` + `timerStartedAt` milliszekundum timestamp). A böngésző a `Date.now()` és a tárolt `timerStartedAt` különbségéből számolja a futó időt. **Túléli a böngésző bezárást** — mindig pontos.

**Indítás** — Kell, hogy a feladatnak legyen projektje. Számlázott feladaton nem indítható. Ha már fut egy stopper egy másik feladaton, az automatikusan leáll (időbejegyzés létrejön), és toast értesítést kapsz. Csapattag csak olyan feladaton indíthat, amihez hozzá van rendelve.

**Leállítás** — Az eltelt idő felkerekítődik percekre (`Math.ceil`), max 16 óra (`MAX_TIMER_MINUTES`). A dátum a leállítás napja (ha éjfélkor átfordult, az új nap). Method: "timer".
- **30 másodperc alatti eset**: Nem ment automatikusan. Toast jelenik meg "Save as 1m" action gombbal — ha rákattintasz, 1 perces bejegyzés mentődik.

**Elvetés (Discard)** — A stopper állapot törlődik, időbejegyzés nélkül.

### Kézi bevitel

Több formátumban megadhatod:
- `30m` → 30 perc
- `2h` → 2 óra (120 perc)
- `1h 30m` → másfél óra (90 perc)
- `1:30` → másfél óra (90 perc)
- `1.5` → másfél óra (90 perc — órának értelmezi)
- `90` → 90 perc (percnek értelmezi)

**Gyorsgombok**: 15m · 30m · 45m · 1h · 2h · 3h · 4h · 6h · 8h — egy kattintás = időbejegyzés azonnal.

**Dátum**: Alapból a mai napra logol, de választhatsz más dátumot is.

### Lebegő stopper widget

Ha fut a stopper, a képernyő jobb alsó sarkában egy kis widget jelenik meg (mobilon bal alsó). Mutatja: feladat neve (kattintható, a feladatra navigál), projekt neve, élő HH:MM:SS számláló, stop gomb. Csak akkor látható, ha stopper fut.

### Szabályok

- Feladatnak **kell** projektje legyen az időlogoláshoz
- Archivált feladatra nem logolhatsz
- Számlázott időbejegyzés **nem szerkeszthető** és **nem törölhető**
- Csapattag csak a **saját** bejegyzéseit szerkesztheti/törölheti
- A `durationMinutes` mindig integer (egész szám), nagyobb mint 0

### Adatmodell — timeEntries tábla

| Mező | Leírás |
|------|--------|
| `taskId` | FK, kötelező |
| `userId` | FK — ki logolta |
| `date` | YYYY-MM-DD (naptári nap, nem UTC) |
| `durationMinutes` | Egész szám (soha nem tizedes) |
| `note` | Opcionális szöveg |
| `method` | `"timer"` / `"manual"` |
| `invoicedInReportId` | Melyik riportban számlázva (jelenlétével lock-olja a bejegyzést) |

---

## Timesheets (Munkaidő-nyilvántartás)

**Mire való?** A saját logolt időd áttekintése heti bontásban.

**Jelenlegi állapot: még nincs kész.** A menüpont létezik (`/my-time`), a sidebar linkje működik, de a felület placeholder. A háttérben minden adat rendelkezésre áll.

**Ami tervben van:** heti nézet napi bontással, számlázható/nem számlázható elkülönítés, projekt és ügyfél szerinti csoportosítás. Adminok és csapattagok egyaránt használhatják (nem admin-only).

---

## Beállítások (Settings)

**Mire való?** A workspace szintű beállítások helye. **Csak admin.** Öt fül:

### General
Alapértelmezett T&M óradíj, ami az egész workspace-re vonatkozik. Új T&M projekt létrehozásakor ez lesz a kiinduló érték.

### Work Categories (Munkakategóriák)
Globális kategóriák kezelése: Design, Development, Copywriting, PM, Testing stb. Minden kategóriához beállítható:
- **Név** (átnevezhető)
- **Szín** (Notion stílusú paletta presetekből)
- **Alapértelmezett személy** (`defaultUserId`) — aki automatikusan ajánlódik ehhez a kategóriához
- **Belső költség óradíj** (`defaultCostRate`)
- **Ügyfél felé számlázási óradíj** (`defaultBillRate`)

A kategóriák archiválhatók és visszaállíthatók — archivált nem jelenik meg a választókban (picker), de a régi hivatkozások megmaradnak. Ha nincs egyetlen kategória sem, egy "Seed" gombbal létrehozhatod az alap készletet.

### Notifications
**Még nincs kész.** Tervben: email összefoglalók, app-on belüli szabályok, @mention beállítások.

### Branding
Ügynökség arculata a PDF számlákon: logó (max 2MB, kép), név, adószám, cím, email, telefon. Ez jelenik meg a PDF számlák fejlécében.



---

## Modulok közti fontos szabályok

### Az idő láncolata
```
Időbejegyzés → Feladat → Projekt → Ügyfél
```
Nem létezhet "gazdátlan" idő — minden bejegyzésnek feladaton és projekten keresztül ügyfélhez kell tartoznia.

### Archiválás kaszkádol, visszaállítás nem
```
Ügyfél archiválás → Projektjei archiválódnak → Feladatai archiválódnak → Stopperek leállnak
```
De ha visszaállítod az ügyfelet, **csak** az ügyfelet kapod vissza — a projektjeit és feladatait egyenként kell visszaállítani.

### Számlázás zárol
- **Számlázott feladat**: projektje nem változtatható, idő nem logolható, stopper nem indítható
- **Számlázott időbejegyzés**: nem szerkeszthető, nem törölhető
- **Dupla számlázás megelőzés**: `invoicedInReportId` ellenőrzés

### Pénznem zárol
Ha az ügyfélnek már van projektje, a pénzneme **nem változtatható**. A projektek és riportok az ügyfél pénznemét öröklik.

### Visszavonás minta (Undo toast — 5 másodperc)
Archivólásnál az elem azonnal eltűnik vizuálisan, de a tényleges mutation **5 másodperces késleltetéssel** fut le. Addig egy "Undo" gomb jelenik meg. Ha rákattintasz, semmi nem történt. Ha nem kattintasz, 5mp után végrehajtódik. Ha a hálózat hibázik, automatikusan visszaáll.

### Ki mit láthat?

| Modul | Admin | Csapattag |
|-------|-------|-----------|
| Feladatok | Mindet | Csak a hozzárendelteket |
| Ügyfelek | Teljes kezelés | Nem látja |
| Projektek | Teljes kezelés | Csak a nevet látja a feladatoknál |
| Számlázás | Teljes | Nem látja |
| Beállítások | Szerkesztheti | Nem látja |
| Stopper | Bármely feladaton | Csak hozzárendelt feladaton |
| Időbejegyzések | Bárkit | Csak a sajátjait |
| Kommentek | Bárhol | Csak hozzárendelt feladatnál |
| Keresés (⌘K) | Mindenben | Csak saját feladatokban |

---


```
