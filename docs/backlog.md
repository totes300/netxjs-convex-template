# Tasks Feature — Backlog

> A Feladatok (Tasks) képernyő teljes implementációs backlogja, iterációkra bontva.
> Minden iteráció a lehető legkisebb, önállóan tesztelhető egység.

---

## Technikai kontextus

- **UI framework**: shadcn/ui (`radix-nova` style, `neutral` base, `lucide` icons)
- **Stack**: Next.js App Router, RSC, TypeScript, Tailwind CSS
- **Layout**: Meglévő `SidebarProvider` + `SidebarInset` minta (`app/dashboard/page.tsx`)
- **Design referencia**: Paper — "Tasks - final version" frame (1440×1024, desktop)
- **Fontok**: Inter, JetBrains Mono

---

## Iteráció 1 — Adatmodell és típusok

**Cél**: A Tasks feature-höz szükséges TypeScript típusok és mock adatok létrehozása.

- [ ] `Task` típus definiálása (id, title, description, status, projectId, assigneeIds, workCategoryId, estimate, billable, dueDate, parentTaskId, isArchived, invoicedInReportId, sortOrder, createdAt, updatedAt)
- [ ] `TaskStatus` union type: `inbox | today | next_up | admin_review | stuck | done`
- [ ] `WorkCategory` típus (id, name, color)
- [ ] `Project` típus (id, name, clientId, billingType) — csak ami a task listához kell
- [ ] `Client` típus (id, name) — csak ami a task listához kell
- [ ] `User` típus (id, name, avatar) — csak ami a task listához kell
- [ ] `ActivityLogEntry` típus (id, taskId, userId, action, metadata, createdAt)
- [ ] Mock adatok létrehozása a design alapján (8 feladat, 3 kategória, 3 ügyfél/projekt, 3 user)

**Tesztelhető**: Típusok importálhatók hiba nélkül, mock adat renderelhető `JSON.stringify`-jal.

---

## Iteráció 2 — Oldal shell és routing

**Cél**: A `/dashboard/tasks` útvonal és az alap oldal struktúra létrehozása a meglévő sidebar layouttal.

- [ ] `app/dashboard/tasks/page.tsx` létrehozása a `SidebarInset` layouton belül
- [ ] Oldal fejléc: "Tasks" cím + "All Tasks" alcím + darabszám badge (pl. "67")
- [ ] Kereső input a fejlécben: "Search or add filter…" placeholder, search ikon

**Tesztelhető**: `/dashboard/tasks` URL betölt, fejléc megjelenik a sidebar mellett.

---

## Iteráció 3 — Sidebar módosítás

**Cél**: A sidebar navigáció frissítése az Agency Flow struktúrára a design alapján.

- [ ] Sidebar logo: "K" monogram + "Agency Flow" szöveg
- [ ] Kereső mező: Search ikon + "Search" szöveg + `⌘K` badge
- [ ] Navigációs elemek: Home, Tasks (count badge-dzsel), Clients, Projects, Reports, Timesheets, Settings
- [ ] "Saved Views" szekció fejléc + "+" gomb
- [ ] Mentett nézet elemek (placeholder): #Today, #Priority: Urgent, #Due This Week (count badge), #All active design, #All completed
- [ ] Aktív állapot jelzés a Tasks menüpontnál

**Tesztelhető**: Sidebar megjeleníti az összes navigációs elemet, Tasks aktív állapotban van.

---

## Iteráció 4 — Státusz tab-ok

**Cél**: A feladat státusz szűrő tab sor implementálása.

- [ ] Tab sor komponens: Active, All, Today, Review, Stuck, Done
- [ ] Minden tab mellett darabszám badge
- [ ] Active tab alapértelmezetten kiválasztva (aláhúzás stílus)
- [ ] Tab kattintásra állapotváltás (kliens oldali state)
- [ ] Tab-ok szűrik a mock feladatlistát státusz szerint
  - Active = `inbox + today + next_up + admin_review + stuck` (minden ami nem `done`)
  - All = minden
  - Today = `today`
  - Review = `admin_review`
  - Stuck = `stuck`
  - Done = `done`

**Tesztelhető**: Tab-ok kattinthatók, a kiválasztott tab vizuálisan megjelölődik, a feladatszámok frissülnek.

---

## Iteráció 5 — Toolbar (Filter, Group, New task, More)

**Cél**: A tab sor alatti toolbar megjelenítése.

- [ ] "Filter" gomb (funnel ikon + "Filter" szöveg)
- [ ] "Group: Category" gomb (szöveg + chevron-down ikon) — dropdown placeholder
- [ ] "+ New task" gomb (plus ikon + "New task" szöveg)
- [ ] "More" gomb (three dots / ellipsis ikon)
- [ ] Toolbar jobb oldalra igazítva (Filter + Group bal, New task + More jobb)
- [ ] Elválasztó vonal a tab-ok és toolbar között

**Tesztelhető**: Toolbar gombok megjelennek a megfelelő pozícióban, kattinthatók (egyelőre nincs action).

---

## Iteráció 6 — Oszlop fejlécek

**Cél**: A táblázat oszlopfejlécek sora a design alapján.

- [ ] Oszlop layout: Checkbox (32px) | Task (240px) | Activity (130px) | Status (110px) | Category (85px) | Client/Project (150px) | Assignee (130px) | Due date (100px) | Time (147px) | Actions (28px)
- [ ] Minden oszlopnév mellett ikon (a designból: layers, activity, status, grid, folder, user, calendar, clock, settings)
- [ ] Task és Due date oszlopoknál rendezés ikon (chevron)
- [ ] Szürke háttér / border-bottom stílus a fejléc sornak

**Tesztelhető**: Oszlopfejlécek megjelennek, ikonokkal, megfelelő szélességekkel.

---

## Iteráció 7 — Kategória csoportosítás fejlécek

**Cél**: A feladatok kategória szerinti csoportosítás fejlécei.

- [ ] Csoport fejléc sor: színes négyzet + kategória név + összecsukás chevron + "N tasks" darabszám
- [ ] Három csoport a mock adatból: Design (szín), Dev (szín), PM (szín)
- [ ] Csoportok összecsukhatók/kinyithatók (toggle state)
- [ ] Összecsukott állapotban a feladat sorok elrejtődnek

**Tesztelhető**: Csoport fejlécek megjelennek, kattintásra összecsukhatók/kinyithatók.

---

## Iteráció 8 — Feladat sorok (alap megjelenítés)

**Cél**: A feladat sorok megjelenítése a táblázatban, a design pontos layoutja szerint.

- [ ] Checkbox oszlop (üres négyzet, vagy kész jelölés)
- [ ] Task oszlop: feladat cím (félkövér) + utolsó tevékenység (szürke, kis betű: "AT commented · 2m ago")
- [ ] Activity oszlop: alfeladat progress (ikon + "3/5"), komment szám (ikon + "3"), csatolmány ikon
- [ ] Status oszlop: pill badge (In Progress / Review / To Do / Done / Stuck) — színkódolt
- [ ] Category oszlop: pill badge (Design / Dev / PM) — kategória színnel
- [ ] Client/Project oszlop: ügyfél név (félkövér) + projekt név (szürke, kis betű)
- [ ] Assignee oszlop: avatar kör (monogram) + név; több assignee esetén "Adam +1" formátum
- [ ] Due date oszlop: naptár ikon + dátum ("Mar 12"); lejárt = piros "Overdue" szöveg
- [ ] Time oszlop: stopper ikon (ha fut) + "HH:MM:SS" idő; play ikon (ha nem fut); üres ha nincs logolt idő
- [ ] Actions oszlop: three dots (more) ikon
- [ ] Hover state a sorokon (háttérszín váltás)

**Tesztelhető**: Mind a 8 mock feladat megjelenik a helyes adatokkal, vizuálisan megegyezik a design-nal.

---

## Iteráció 9 — "Add task" inline sor

**Cél**: Kategória csoportokon belüli "Add task..." sor.

- [ ] Minden csoport alján "Add task..." sor (plus ikon + szöveg)
- [ ] Kattintásra a sor input mezővé alakul (cím bevitel)
- [ ] Enter: feladat létrehozása (mock — state-be hozzáadás inbox státusszal, billable=true, az adott kategóriával)
- [ ] Escape: bevitel elvetése, visszaáll az "Add task..." szöveg
- [ ] Üres cím nem engedélyezett

**Tesztelhető**: "Add task..." kattintható, cím beírása + Enter után új feladat sor jelenik meg a csoportban.

---

## Iteráció 10 — Feladat cím kereső

**Cél**: A fejlécben lévő kereső mező működése.

- [ ] Input mező a "Search or add filter…" placeholder-rel
- [ ] Gépelés közben a feladatlista szűrődik cím alapján (case-insensitive)
- [ ] Üres kereső = minden feladat megjelenik
- [ ] A szűrés a csoportosítással együtt működik (üres csoportok eltűnnek)
- [ ] Debounce a keresésre (300ms)

**Tesztelhető**: Keresőbe gépelve a lista valós időben szűrődik, törléskor visszaáll.

---

## Iteráció 11 — Checkbox kijelölés és tömeges műveletek

**Cél**: Feladatok kijelölése checkboxszal és bulk action bar.

- [ ] Fejléc checkbox: összes kijelölése / kijelölés törlése
- [ ] Feladat sor checkbox: egyedi kijelölés
- [ ] Kijelölés számláló: "X selected" megjelenítés
- [ ] Max 50 kijelölés korlátozás
- [ ] Bulk action bar megjelenése kijelölés esetén: státusz váltás, személy hozzárendelés, archiválás gombok
- [ ] Bulk státusz váltás (done státusz csak admin — egyelőre mindent engedünk, jogosultság később)
- [ ] Bulk archiválás

**Tesztelhető**: Checkbox-ok kattinthatók, bulk bar megjelenik, műveletek végrehajtódnak a kijelölt feladatokon.

---

## Iteráció 12 — Inline szerkesztés a táblázatban

**Cél**: A táblázat celláinak közvetlen szerkeszthetősége.

- [ ] Cím: kattintásra inline input, Enter mentés, Escape elvetés
- [ ] Status: kattintásra dropdown a 6 státusszal
- [ ] Category: kattintásra dropdown a kategóriákkal
- [ ] Assignee: kattintásra multi-select dropdown a csapattagokkal
- [ ] Due date: kattintásra date picker (shadcn Calendar)
- [ ] Billable: toggle switch (oszlop egyelőre nem látszik a designban — kihagyható)
- [ ] Estimate: kattintásra inline input (HH:MM formátum)

**Tesztelhető**: Minden szerkeszthető cella kattintásra módosítható, a változás azonnal megjelenik.

---

## Iteráció 13 — Csoportosítás váltás

**Cél**: A "Group: Category" dropdown működtetése.

- [ ] Dropdown opciók: Category, Client, Project, Assignee, Status, None
- [ ] Csoportosítás váltásakor a feladatlista újra rendeződik az adott mező szerint
- [ ] "None" esetén nincs csoportosítás, egyszerű lista
- [ ] A csoport fejlécek dinamikusan generálódnak az adott mező értékei alapján
- [ ] Csoport fejlécek a kiválasztott csoportosításnak megfelelő színt/ikont használnak

**Tesztelhető**: Dropdown váltásakor a lista azonnal újra csoportosítódik, a fejlécek helyesek.

---

## Iteráció 14 — Szűrő panel

**Cél**: A "Filter" gomb mögötti szűrő panel megvalósítása.

- [ ] Filter gomb kattintásra kinyit egy szűrő panelt (a tab sor alatt)
- [ ] Szűrő opciók: Client, Project, Assignee, Category, Due date range
- [ ] Szűrők kombinálhatók (AND logika)
- [ ] Aktív szűrők jelzése (badge a Filter gombon)
- [ ] "Clear all" gomb az összes szűrő törléséhez
- [ ] Szűrés a csoportosítással és kereséssel együtt működik

**Tesztelhető**: Szűrők beállíthatók, a lista szűrődik, "Clear all" visszaállít mindent.

---

## Iteráció 15 — Mentett nézetek (Saved Views)

**Cél**: Szűrő + csoportosítás kombinációk elmentése és betöltése.

- [ ] Mentett nézet létrehozása: aktuális szűrők + csoportosítás + aktív tab elmentése névvel
- [ ] Mentett nézet megjelenése a sidebar "Saved Views" szekcióban
- [ ] Kattintásra betölti a mentett szűrőkombinációt
- [ ] Átnevezés (inline edit a sidebar-ban)
- [ ] Törlés (context menu vagy ikon)
- [ ] "+" gomb a sidebar szekcióban: jelenlegi állapot mentése

**Tesztelhető**: Nézet menthető, betölthető, átnevezhető, törölhető.

---

## Iteráció 16 — Rendezés

**Cél**: Oszlopfejléc kattintással rendezés.

- [ ] Task oszlop: A-Z / Z-A rendezés cím alapján
- [ ] Due date oszlop: legkorábbi / legkésőbbi rendezés
- [ ] Rendezés ikon vizuális jelzés (chevron up/down)
- [ ] Rendezés a csoportosításon belül működik (csoportokon belüli sorrend)
- [ ] Alapértelmezett rendezés: nincs explicit (a backend sorrendje)

**Tesztelhető**: Oszlopfejlécre kattintva a sorok sorrendje változik, ikon jelzi az irányt.

---

## Iteráció 17 — Paginálás

**Cél**: 50 feladat oldalanként megjelenítés, "Load More" gomb.

- [ ] Első 50 feladat megjelenítése
- [ ] "Load More" gomb az utolsó sor alatt
- [ ] Kattintásra további 50 feladat betöltése
- [ ] Ha nincs több, a gomb eltűnik
- [ ] Csoportosítás + szűrés + keresés után a paginálás újraindul

**Tesztelhető**: 50-nél több mock feladattal a "Load More" gomb megjelenik és működik.

---

## Iteráció 18 — Feladat részletek dialógus — Áttekintés tab

**Cél**: Feladat sorra kattintva megnyíló dialógus az Áttekintés (Overview) fülön.

- [ ] Dialog/Sheet komponens megnyitása feladat sorra kattintva (nem checkbox, nem more gomb)
- [ ] 4 fül: Áttekintés, Idő, Kommentek, Csatolmányok
- [ ] Áttekintés tab tartalma:
  - [ ] Cím szerkesztése (inline)
  - [ ] Metaadatok: projekt, assignees, kategória, becslés, billable toggle, due date, státusz
  - [ ] Leírás mező: rich text szerkesztő (Tiptap) — placeholder implementáció egyszerű textarea-val, Tiptap integráció későbbi iteráció
  - [ ] Auto-mentés 1mp debounce-szal
  - [ ] Alfeladatok szekció (lásd külön iteráció)
  - [ ] Időmérő szekció (stopper indítás/leállítás gomb + futó idő, ha van)

**Tesztelhető**: Feladatra kattintva dialog megnyílik, metaadatok megjelennek és szerkeszthetők.

---

## Iteráció 19 — Alfeladatok

**Cél**: Alfeladatok kezelése a feladat részletek dialógusban.

- [ ] Alfeladat lista megjelenítése (checkbox + cím)
- [ ] Új alfeladat hozzáadása (input + Enter)
- [ ] Alfeladat készre jelölése (checkbox toggle)
- [ ] Alfeladat törlése
- [ ] Sorrend változtatás fel/le nyilakkal
- [ ] Progress bar: "2/5 done" megjelenítés
- [ ] Alfeladat örökli a szülő projektjét
- [ ] Max 1 szint mélység (alfeladatnak nem lehet al-alfeladata)
- [ ] Fő feladat nem záródik le automatikusan, ha minden alfeladat kész

**Tesztelhető**: Alfeladatok CRUD működik, progress bar frissül, sorrend változtatható.

---

## Iteráció 20 — Feladat részletek — Idő tab

**Cél**: Az Idő fül tartalma a feladat dialógusban.

- [ ] Logolt időbejegyzések listája (dátum, időtartam, személy, method ikon, note)
- [ ] Kézi időbevitel form: duration input (multi-format: 30m, 2h, 1h30m, 1:30, 1.5, 90) + dátum + note
- [ ] Gyorsgombok: 15m, 30m, 45m, 1h, 2h, 3h, 4h, 6h, 8h
- [ ] Időbejegyzés szerkesztése (saját bejegyzés)
- [ ] Időbejegyzés törlése (saját bejegyzés)
- [ ] Összesítő: összes logolt idő a feladaton

**Tesztelhető**: Időbejegyzések megjelennek, kézi bevitel működik, gyorsgombok egy kattintással létrehoznak bejegyzést.

---

## Iteráció 21 — Feladat részletek — Kommentek tab

**Cél**: A Kommentek fül tartalma.

- [ ] Kommentek listája (szerző avatar + név, dátum, tartalom)
- [ ] Új komment írása (egyszerű textarea, Tiptap később)
- [ ] Saját komment törlése
- [ ] @megemlítés (egyszerű `@` + felhasználó kiválasztás dropdown)
- [ ] Megemlített felhasználók kiemelése a komment szövegben

**Tesztelhető**: Kommentek megjelennek, új komment írható, törlés és @mention működik.

---

## Iteráció 22 — Feladat részletek — Csatolmányok tab

**Cél**: A Csatolmányok fül tartalma.

- [ ] Csatolt fájlok listája (fájlnév, méret, feltöltő, dátum)
- [ ] Fájl feltöltés (drag-and-drop + fájlválasztó) — mock implementáció
- [ ] Fájl letöltés link
- [ ] Fájl törlése (feltöltő vagy admin)
- [ ] Korlátok érvényesítése: max 10MB/fájl, max 20 fájl/feladat, típus ellenőrzés

**Tesztelhető**: Fájl feltölthető (mock), lista megjelenik, törlés működik, korlátok jelzik a hibát.

---

## Iteráció 23 — Tevékenységnapló

**Cél**: A tevékenységnapló megjelenítése.

- [ ] Feladat listában: utolsó tevékenység (személy monogram + cselekvés + relatív idő) — ez már az Iteráció 8-ban vizuálisan megjelent, most logikailag kötjük az ActivityLog-hoz
- [ ] Feladat részletekben: teljes napló lista (legújabb felül)
- [ ] 50 bejegyzés oldalanként, "Load More"
- [ ] Események rögzítése (mock): stopper indítás/leállítás, idő hozzáadás, komment, fájl, státusz, assignee, projekt, leírás szerkesztés

**Tesztelhető**: A tevékenységnapló megjelenik a feladat részleteiben, az utolsó bejegyzés a listában is látszik.

---

## Iteráció 24 — Feladat duplikálás és törlés

**Cél**: Feladat duplikálás és törlés/archiválás a "more" menüből.

- [ ] Three dots menü opciók: Duplikálás, Archiválás, Törlés (admin)
- [ ] Duplikálás: új feladat inbox státuszban, másolja: cím, leírás, projekt, assignees, kategória, becslés, billable. Nem másolja: alfeladatok, kommentek, csatolmányok, időbejegyzések.
- [ ] Archiválás: soft delete — feladat eltűnik a listából + kaszkád alfeladatokra
- [ ] Archiválás undo toast (5mp visszavonási ablak)
- [ ] Törlés (hard delete): AlertDialog megerősítés, ha van idő → archiválás javaslat
- [ ] Számlázott feladat zárolás: szerkesztés, időlogolás, stopper tiltva

**Tesztelhető**: More menü működik, duplikálás új feladatot hoz létre, archiválás undo toast-tal eltünteti, törlés megerősítéssel végleg töröl.

---

## Iteráció 25 — Projekt-függő szabályok

**Cél**: A specifikációban leírt üzleti szabályok érvényesítése.

- [ ] Projekt nélküli feladatra nem logolható idő — timer gomb tiltott, hibaüzenet
- [ ] Ha van logolt idő a feladaton, nem vihető át másik projektbe — lock ikon + "Cannot change: has time entries" üzenet
- [ ] Auto-assign javaslat: ha a projekten van default assignee az adott kategóriához, felajánlás (toast/popover)

**Tesztelhető**: Szabálysértés esetén a UI tiltja a műveletet és érthetően jelzi az okot.

---

## Iteráció 26 — Mobil nézet

**Cél**: Reszponzív megjelenítés mobilon.

- [ ] Feladatlista: kártya nézet (nem táblázat) — cím, státusz, kategória, due date
- [ ] FAB gomb feladat létrehozáshoz (jobb alsó sarok)
- [ ] Feladat részletek: teljes képernyős sheet
- [ ] Sidebar: rejtett, hamburger menüvel elérhető
- [ ] Tab-ok horizontálisan görgethetők

**Tesztelhető**: Keskeny viewportban a layout átválik, FAB megjelenik, feladat részletek sheet-ként nyílnak.

---

## Összefoglaló

| # | Iteráció | Függőség |
|---|----------|----------|
| 1 | Adatmodell és típusok | — |
| 2 | Oldal shell és routing | 1 |
| 3 | Sidebar módosítás | — |
| 4 | Státusz tab-ok | 1, 2 |
| 5 | Toolbar | 2 |
| 6 | Oszlop fejlécek | 2 |
| 7 | Kategória csoportosítás fejlécek | 1, 6 |
| 8 | Feladat sorok | 1, 6, 7 |
| 9 | "Add task" inline sor | 7, 8 |
| 10 | Feladat cím kereső | 8 |
| 11 | Checkbox és tömeges műveletek | 8 |
| 12 | Inline szerkesztés | 8 |
| 13 | Csoportosítás váltás | 7, 8 |
| 14 | Szűrő panel | 8 |
| 15 | Mentett nézetek | 3, 14 |
| 16 | Rendezés | 6, 8 |
| 17 | Paginálás | 8 |
| 18 | Feladat részletek — Áttekintés | 8 |
| 19 | Alfeladatok | 18 |
| 20 | Feladat részletek — Idő tab | 18 |
| 21 | Feladat részletek — Kommentek | 18 |
| 22 | Feladat részletek — Csatolmányok | 18 |
| 23 | Tevékenységnapló | 8, 18 |
| 24 | Duplikálás és törlés | 8, 18 |
| 25 | Projekt-függő szabályok | 8, 20 |
| 26 | Mobil nézet | 8, 18 |
