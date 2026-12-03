# Návrh procesu nástupu a odchodu zamestnanca

Tento projekt obsahuje návrh nástupu a odchodu zamestnanca pre fiktívnu advokátskú kanceláriu **Alfa Legal, s. r. o.** Cieľom návrhu je sprehľadniť celé procesy a čo najviac ich automatizovať pomocou existujúcich nástrojov Microsoft 365 bez potreby novej softvérovej investície.

## Cieľ projektu

Návrh rieši najmä:

- neúplné a rôznorodé informácie o novom zamestnancovi,
- oneskorené alebo nespracované prístupy,
- absenciu evidencie pracovných pomôcok,
- neprehľadný stav nástupu a odchodu,
- chýbajúce záznamy o povinných kontrolách,
- nedostatočnú automatizáciu externých a interných úloh.

## Obsah riešenia

### Analýza a návrh

- mapa súčasného procesu nástupu,
- identifikácia slabých miest a rizík,
- návrh cieľového procesu v Microsoft 365,
- návrh rozšírenia procesu pre odchod zamestnanca,
- postup zavedenia a testovania.

### Komunikácia zmeny

- krátka pripravená komunikácia pre vedúcich tímov,
- kedy sa nový postup začne používať,
- čo majú vedúci po novom odosielať,
- kto je kontaktná osoba pri otázkach.

## Navrhnutá architektúra nástupu

Centrálnym bodom procesu je formulár Microsoft Forms. Power Automate podľa údajov z formulára založí prípad, vytvorí úlohy a priradí vlastníkov a termíny.

| Nástroj                       | Úloha                                                         |
| ----------------------------- | ------------------------------------------------------------- |
| Microsoft Forms               | Jednotný vstupný formulár vedúceho tímu                       |
| Microsoft Power Automate      | Spustenie workflow, kontrola povinných polí a vytvorenie úloh |
| SharePoint List               | Centrálna evidencia stavu nástupu                             |
| Microsoft Planner             | Úlohy, vlastníci, termíny a pripomienky                       |
| SharePoint                    | Kontrolované uloženie zmluvy, poučení a aktuálnych smerníc    |
| Outlook / Teams               | Automatické upozornenia a eskalácie                           |
| CRM a dochádzkový systém      | Evidencia pripravených prístupov podľa role                   |
| Excel alebo SharePoint Report | Zobrazenie nehotových úloh a omeškaní                         |

## Archify workflow

Interaktívny diagram cieľového procesu nástupu je dostupný tu:

- [Workflow nástupu zamestnanca v M365](.archify/workflow-onboarding-alfa-legal/onboarding-alfa-legal.html)

Zdrojový Archify kandidát a technické výstupy:

- [Archify kandidát](.archify/workflow-onboarding-alfa-legal/candidate.json)
- [Sumár finálneho overenia](.archify/workflow-onboarding-alfa-legal/onboarding-alfa-legal.finalize-summary.json)

Diagram ukazuje:

- vstupnú žiadosť vedúceho tímu,
- kontrolu povinných údajov,
- paralelnú prípravu HR, IT a pracovných pomôcok,
- kontrolu pripravenosti pred nástupom,
- prvý deň nového zamestnanca,
- eskaláciu, keď úloha nie je dokončená.

## Zodpovednosti

| Rola                               | Zodpovednosť                                                         |
| ---------------------------------- | -------------------------------------------------------------------- |
| Vedúci tímu                        | Odoslať formulár vo Forms s úplnými údajmi a potvrdiť potreby tímu   |
| HR asistentka                      | Overiť údaje, pripraviť zmluvu a HR checklist, sledovať celkový stav |
| Power Automate                     | Založiť prípad, vytvoriť úlohy, spustiť pripomienky a eskalácie      |
| IT dodávateľ a správcovia systémov | Poskytnúť a otestovať prístupy; potvrdiť dokončenie úlohy            |
| Procesná manažérka                 | Zabezpečiť pracovné pomôcky, kľúče a zaúčanie                        |
| Nový zamestnanec                   | Prevziať pomôcky, podpísať povinné poučenia a nastudovať smernice    |

## Kontrolné body

1. **Úplnosť žiadosti** – bez povinných údajov sa proces nespustí.
2. **Príprava pred nástupom** – HR, IT, pracovné pomôcky a zaúčanie musia mať stav hotovo.
3. **Dátum nástupu** – stredisko HR musí potvrdiť, že všetky povinné úlohy sú dokončené.
4. **Prvý deň** – osoba musí potvrdiť prevzatie pomôcok a dostupnosť povinných záznamov.
5. **Uzavretie prípadu** – po dokončení podpisov a evidencie sa proces uzavrie.

## Návrh procesu odchodu

Odchod sa začne na základe výpovede, dohody alebo oficiálneho oznámenia vedúcimi. Power Automate založí prípad odchodu, vypočítá deň posledného pracovného dňa a vytvorí úlohy pre HR, IT, správcov systémov a prevádzku.

Osobitnú pozornosť treba venovať:

- okamžitému zrušení prístupu v deň odchodu alebo presnej definovanej lehote,
- zmenám e-mailu, delegácií a ďalších prístupov,
- vráteniu notebooku, telefónu, kľúčov a bezpečnostných pomôcok,
- zmene kódu na alarm,
- preneseniu alebo archivácii obchodných informácií podľa pravidiel,
- vydaniu potvrdení a príprave podkladov na mzdy,
- evidencii lekárskych prehliadok a iných povinných záznamov,
- včasnému upozorneniu, aby odchod nebol známy iba v posledných dňoch.

## Zavedenie

### Hneď po schválení

- vytvoriť SharePoint List „Nástupy a odchody“,
- vytvoriť Microsoft Form pre vedúcich tímov,
- upraviť pracovnú zmluvu ako riadenú šablónu,
- aktualizovať a centrálne uložiť interné smernice,
- doplniť chýbajúci checklist so zodpovednými osobami a termínmi,
- definovať povinné polia a stavové hodnoty.

### Automatizácia

- nastaviť Power Automate workflow pre nástup,
- vytvoriť Planner plán a úlohy podľa štandardnej šablóny,
- zasielať pripomienky pred dátumom nástupu,
- eskalovať omeškané úlohy HR a vedúcemu tímu,
- vytvoriť dashboard s stavom všetkých aktuálnych prípadov,
- rozšíriť riešenie o identickú štruktúru pre odchody.

### Pred spustením

Pred ostrým spustením sa vykonajú testy pre:

- úplné a neúplné údaje vo formulári,
- vytvorenie všetkých úloh a vlastníkov,
- omeškanú úlohu a eskaláciu,
- prístup IT dodávateľa a systémových správcov,
- stav notebooku a pracovných pomôcok,
- podpis poučení a prevzatie v prvý deň,
- aktualizované smernice,
- dátum odchodu a termín zrušenia prístupov,
- prístupové oprávnenia k SharePointu a citlivým HR údajom.

Testovanie sa má vykonať na pilotnej osobe a potom na malej skupine, až následne sa postup zapne pre všetky tímy.

## Checklist nástupu

Finálny checklist má podľa návrhu obsahovať:

- základné údaje zamestnanca,
- schválenú pozíciu, úväzok a dátum nástupu,
- pracovnú zmluvu,
- požadované oprávnenia,
- lekársku prehliadku, ak je povinná,
- BOZP,
- ochranu osobných údajov,
- mlčanlivosť,
- pracovný notebook,
- telefón,
- kľúče a alarm,
- zaúčanie do interných procesov,
- dostupnosť aktuálnych smerníc,
- prevzatie pomôcok a potvrdenie prvého dňa.

## Štruktúra projektu

```text
.archify/
└── workflow-onboarding-alfa-legal/
    ├── candidate.json
    ├── onboarding-alfa-legal.html
    └── onboarding-alfa-legal.finalize-summary.json
README.md
```
