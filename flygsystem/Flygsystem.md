# Flygsystem – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

30 påhittade system som används i flygplatsdriften. De kompletterar de 59 IT-systemen i `02_Organisation_och_system.xlsx`. Produktnamnen är fiktiva. Klassningen följer LIS (K/R/T 0–3), och alla systemförvaltare sitter på huvudkontoret i Edsbyn.

9 av 30 system kräver säkerhetsprövning med 15–20 dagars ledtid. Beställ dem dag 1.

Samma data finns som `Flygsystem.csv` (semikolonseparerad, öppnas i Excel).

| ID | System | Produkt | Zon | Används på | Ägande grupp | Systemförvaltare | KRT | Säkerhetsprövning | Ledtid | Beställ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FLY001 | Banförhållanderapportering (RCR) | RunwayWatch (fiktiv) | OP | Alla tre | Flyginformation och skyltning | Anna Hedlund (anna.hedlund@swedin.flyg) | K1-R3-T3 | Nej | 5 | [Beställ](https://omada.swedin.flyg/bestall/FLY001) |
| FLY002 | Flygfältsbelysning (AGL) | LumaField Control (fiktiv) | OT | Alla tre | Passer- och säkerhetssystem | Tiina Salminen (tiina.salminen@swedin.flyg) | K2-R3-T3 | Ja | 20 | [Beställ](https://omada.swedin.flyg/bestall/FLY002) |
| FLY003 | Dockningssystem för flygplan (VDGS) | DockPilot (fiktiv) | OT | Edsbyn, Bohus | Incheckning och gate | Timo Heikkinen (timo.heikkinen@swedin.flyg) | K1-R3-T3 | Nej | 7 | [Beställ](https://omada.swedin.flyg/bestall/FLY003) |
| FLY004 | Styrsystem passagerarbryggor | BridgeLink (fiktiv) | OT | Edsbyn | Incheckning och gate | Camilla Holm (camilla.holm@swedin.flyg) | K1-R3-T3 | Nej | 7 | [Beställ](https://omada.swedin.flyg/bestall/FLY004) |
| FLY005 | Turnaroundplanering | TurnPlan (fiktiv) | OP | Alla tre | Flyginformation och skyltning | Anna Hedlund (anna.hedlund@swedin.flyg) | K1-R2-T3 | Nej | 3 | [Beställ](https://omada.swedin.flyg/bestall/FLY005) |
| FLY006 | Avisningshantering | DeIce Manager (fiktiv) | OP | Alla tre | Flyginformation och skyltning | Daniel Dahl (daniel.dahl@swedin.flyg) | K1-R3-T3 | Nej | 3 | [Beställ](https://omada.swedin.flyg/bestall/FLY006) |
| FLY007 | Bränsledepå och tankning | FuelTrack (fiktiv) | OP | Alla tre | Integration | Sara Rahman (sara.rahman@swedin.flyg) | K2-R3-T2 | Nej | 5 | [Beställ](https://omada.swedin.flyg/bestall/FLY007) |
| FLY008 | Fordonsspårning flygsidan | AirsideTrack (fiktiv) | IOT | Alla tre | Nätverk och kommunikation | Sahra Warsame (sahra.warsame@swedin.flyg) | K2-R2-T2 | Ja | 15 | [Beställ](https://omada.swedin.flyg/bestall/FLY008) |
| FLY009 | Körtillstånd flygsidan | DrivePermit (fiktiv) | SERVER | Alla tre | Passer- och säkerhetssystem | Johanna Holm (johanna.holm@swedin.flyg) | K2-R3-T1 | Nej | 2 | [Beställ](https://omada.swedin.flyg/bestall/FLY009) |
| FLY010 | Kortproduktion och ID-kort | BadgeForge (fiktiv) | OT | Alla tre | Passer- och säkerhetssystem | Johanna Holm (johanna.holm@swedin.flyg) | K3-R3-T2 | Ja | 20 | [Beställ](https://omada.swedin.flyg/bestall/FLY010) |
| FLY011 | Säkerhetskontroll, skannerhantering | ScreenCentral (fiktiv) | OT | Alla tre | Passer- och säkerhetssystem | Fredrik Sundqvist (fredrik.sundqvist@swedin.flyg) | K3-R3-T3 | Ja | 20 | [Beställ](https://omada.swedin.flyg/bestall/FLY011) |
| FLY012 | Kömätning och passagerarflöde | FlowSense (fiktiv) | IOT | Alla tre | Data, analys och AI | Dilan Rashid (dilan.rashid@swedin.flyg) | K1-R2-T2 | Nej | 2 | [Beställ](https://omada.swedin.flyg/bestall/FLY012) |
| FLY013 | Boardingkortsläsare vid gate (BGR) | GateScan (fiktiv) | OP | Alla tre | Incheckning och gate | Elin Holm (elin.holm@swedin.flyg) | K2-R3-T3 | Nej | 5 | [Beställ](https://omada.swedin.flyg/bestall/FLY013) |
| FLY014 | Högtalarsystem och utrop (PA) | VoiceTerminal (fiktiv) | OP | Alla tre | Flyginformation och skyltning | Nikos Papadopoulos (nikos.papadopoulos@swedin.flyg) | K1-R2-T3 | Nej | 3 | [Beställ](https://omada.swedin.flyg/bestall/FLY014) |
| FLY015 | Hittegods och försenat bagage | BagFinder (fiktiv) | SERVER | Alla tre | Bagagesystem | Anna Sundqvist (anna.sundqvist@swedin.flyg) | K2-R2-T1 | Nej | 2 | [Beställ](https://omada.swedin.flyg/bestall/FLY015) |
| FLY016 | Frakt och cargo | CargoDesk (fiktiv) | SERVER | Edsbyn | Integration | Dilan Barzani (dilan.barzani@swedin.flyg) | K2-R3-T2 | Ja | 15 | [Beställ](https://omada.swedin.flyg/bestall/FLY016) |
| FLY017 | Slotkoordinering | SlotSync (fiktiv) | OP | Alla tre | Flyginformation och skyltning | Nikos Papadopoulos (nikos.papadopoulos@swedin.flyg) | K2-R3-T2 | Nej | 5 | [Beställ](https://omada.swedin.flyg/bestall/FLY017) |
| FLY018 | NOTAM och flyginformationstjänst (AIS) | NoticeHub (fiktiv) | OP | Alla tre | Flyginformation och skyltning | Nikos Papadopoulos (nikos.papadopoulos@swedin.flyg) | K0-R3-T3 | Nej | 5 | [Beställ](https://omada.swedin.flyg/bestall/FLY018) |
| FLY019 | Väderinformation (METAR/TAF) | SkyMet Display (fiktiv) | OP | Alla tre | Flyginformation och skyltning | Daniel Dahl (daniel.dahl@swedin.flyg) | K0-R3-T3 | Nej | 1 | [Beställ](https://omada.swedin.flyg/bestall/FLY019) |
| FLY020 | Flygplatsens ledningscentral (APOC) | OpsView (fiktiv) | OP | Edsbyn | Data, analys och AI | Ida Norberg (ida.norberg@swedin.flyg) | K2-R3-T3 | Ja | 15 | [Beställ](https://omada.swedin.flyg/bestall/FLY020) |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | RescueAlert (fiktiv) | OT | Alla tre | Passer- och säkerhetssystem | Johanna Holm (johanna.holm@swedin.flyg) | K2-R3-T3 | Ja | 15 | [Beställ](https://omada.swedin.flyg/bestall/FLY021) |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | RadioBridge (fiktiv) | OT | Alla tre | Nätverk och kommunikation | Ananya Patel (ananya.patel@swedin.flyg) | K3-R3-T3 | Ja | 20 | [Beställ](https://omada.swedin.flyg/bestall/FLY022) |
| FLY023 | Krisledning och beredskap | CrisisBoard (fiktiv) | SERVER | Alla tre | IT-säkerhet | Karl Wallin (karl.wallin@swedin.flyg) | K3-R3-T3 | Ja | 15 | [Beställ](https://omada.swedin.flyg/bestall/FLY023) |
| FLY024 | Avvikelserapportering (SMS) | SafeReport (fiktiv) | SERVER | Alla tre | Ekonomi- och HR-system | Oskar Wiśniewski (oskar.wisniewski@swedin.flyg) | K2-R3-T1 | Nej | 0 | [Beställ](https://omada.swedin.flyg/bestall/FLY024) |
| FLY025 | Fågel- och viltrapportering | WildWatch (fiktiv) | SERVER | Alla tre | Flyginformation och skyltning | Anna Hedlund (anna.hedlund@swedin.flyg) | K0-R2-T2 | Nej | 1 | [Beställ](https://omada.swedin.flyg/bestall/FLY025) |
| FLY026 | Bullermätning och miljöövervakning | NoiseTrack (fiktiv) | IOT | Alla tre | Data, analys och AI | Dilan Rashid (dilan.rashid@swedin.flyg) | K1-R3-T1 | Nej | 2 | [Beställ](https://omada.swedin.flyg/bestall/FLY026) |
| FLY027 | Flygplatsavgifter och debitering | AeroBill (fiktiv) | SERVER | Alla tre | Ekonomi- och HR-system | Karl Holm (karl.holm@swedin.flyg) | K2-R3-T2 | Nej | 5 | [Beställ](https://omada.swedin.flyg/bestall/FLY027) |
| FLY028 | Personalplanering markservice | ShiftPlanner (fiktiv) | SERVER | Alla tre | Ekonomi- och HR-system | Gustav Sjöberg (gustav.sjoberg@swedin.flyg) | K2-R2-T2 | Nej | 0 | [Beställ](https://omada.swedin.flyg/bestall/FLY028) |
| FLY029 | Parkering och taxi | ParkFlow (fiktiv) | DMZ | Alla tre | Integration | Dilan Barzani (dilan.barzani@swedin.flyg) | K2-R2-T2 | Nej | 2 | [Beställ](https://omada.swedin.flyg/bestall/FLY029) |
| FLY030 | Flygplatsstatistik och rapportering | AirStats (fiktiv) | SERVER | Alla tre | Data, analys och AI | Ida Norberg (ida.norberg@swedin.flyg) | K1-R3-T1 | Nej | 1 | [Beställ](https://omada.swedin.flyg/bestall/FLY030) |

Beställningslänkarna går till den fiktiva Omada-portalen på domänen `swedin.flyg`.

## Kolumner

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| System | Systemets namn |
| Zon | Nätverkszon där systemet finns (se sakerhet/README.md) |
| Produkt | Produkt eller fiktivt produktnamn |
| Kategori | Systemkategori |
| Används på | Vilka flygplatser systemet används på |
| Ägande grupp | IT-grupp som äger systemet |
| Systemförvaltare | Ansvarig systemförvaltare på IT |
| E-post systemförvaltare | Systemförvaltarens e-post |
| KRT enligt LIS | Klassning enligt LIS, till exempel K2-R3-T3 |
| Behörighetsroller | Roller som finns i systemet |
| Beställs via | Hur behörigheten beställs |
| Ledtid (dagar) | Ledtid i arbetsdagar från beställning till behörighet |
| Kräver säkerhetsprövning | Om behörigheten kräver säkerhetsprövning (Ja/Nej) |
| Beställningslänk | Fiktiv länk till beställning i Omada |
