# Flygsystem – SweDin Airports

30 påhittade system som används i flygplatsdriften. De kompletterar de 59 IT-systemen i `02_Organisation_och_system.xlsx`. Produktnamnen är fiktiva. Klassningen följer LIS (K/R/T 0–3), och alla systemförvaltare sitter på huvudkontoret i Edsbyn.

9 av 30 system kräver säkerhetsprövning med 15–20 dagars ledtid. Beställ dem dag 1.

Samma data finns som `Flygsystem.csv` (semikolonseparerad, öppnas i Excel).

| ID | System | Produkt | Används på | Ägande grupp | Systemförvaltare | KRT | Behörighetsroller | Ledtid | Säkerhetsprövning | Beställ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FLY001 | Banförhållanderapportering (RCR) | RunwayWatch (fiktiv) | Alla tre | Flyginformation och skyltning | Anna Hedlund | K1-R3-T3 | Läsbehörighet; Rapportör banpersonal; Systemadministratör | 5 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY001) |
| FLY002 | Flygfältsbelysning (AGL) | LumaField Control (fiktiv) | Alla tre | Passer- och säkerhetssystem | Tiina Salminen | K2-R3-T3 | Övervakning; Operatör torn; Underhållstekniker; Systemadministratör | 20 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY002) |
| FLY003 | Dockningssystem för flygplan (VDGS) | DockPilot (fiktiv) | Edsbyn, Bohus | Incheckning och gate | Timo Heikkinen | K1-R3-T3 | Läsbehörighet; Operatör ramp; Systemadministratör | 7 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY003) |
| FLY004 | Styrsystem passagerarbryggor | BridgeLink (fiktiv) | Edsbyn | Incheckning och gate | Camilla Holm | K1-R3-T3 | Operatör; Underhållstekniker; Systemadministratör | 7 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY004) |
| FLY005 | Turnaroundplanering | TurnPlan (fiktiv) | Alla tre | Flyginformation och skyltning | Anna Hedlund | K1-R2-T3 | Läsbehörighet; Planerare; Arbetsledare ramp; Administratör | 3 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY005) |
| FLY006 | Avisningshantering | DeIce Manager (fiktiv) | Alla tre | Flyginformation och skyltning | Daniel Dahl | K1-R3-T3 | Läsbehörighet; Avisningsledare; Administratör | 3 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY006) |
| FLY007 | Bränsledepå och tankning | FuelTrack (fiktiv) | Alla tre | Integration | Sara Rahman | K2-R3-T2 | Läsbehörighet; Tankoperatör; Ekonomi; Administratör | 5 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY007) |
| FLY008 | Fordonsspårning flygsidan | AirsideTrack (fiktiv) | Alla tre | Nätverk och kommunikation | Sahra Warsame | K2-R2-T2 | Läsbehörighet; Trafikledare flygsida; Administratör | 15 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY008) |
| FLY009 | Körtillstånd flygsidan | DrivePermit (fiktiv) | Alla tre | Passer- och säkerhetssystem | Johanna Holm | K2-R3-T1 | Sökande; Handläggare; Utbildare; Administratör | 2 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY009) |
| FLY010 | Kortproduktion och ID-kort | BadgeForge (fiktiv) | Alla tre | Passer- och säkerhetssystem | Johanna Holm | K3-R3-T2 | Handläggare; Kortproducent; Systemadministratör | 20 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY010) |
| FLY011 | Säkerhetskontroll, skannerhantering | ScreenCentral (fiktiv) | Alla tre | Passer- och säkerhetssystem | Fredrik Sundqvist | K3-R3-T3 | Övervakning; Kontrollant; Gruppledare; Systemadministratör | 20 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY011) |
| FLY012 | Kömätning och passagerarflöde | FlowSense (fiktiv) | Alla tre | Data, analys och AI | Dilan Rashid | K1-R2-T2 | Läsbehörighet; Analytiker; Administratör | 2 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY012) |
| FLY013 | Boardingkortsläsare vid gate (BGR) | GateScan (fiktiv) | Alla tre | Incheckning och gate | Elin Holm | K2-R3-T3 | Supporttekniker; Gateagent; Administratör | 5 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY013) |
| FLY014 | Högtalarsystem och utrop (PA) | VoiceTerminal (fiktiv) | Alla tre | Flyginformation och skyltning | Nikos Papadopoulos | K1-R2-T3 | Utropare; Innehållsredaktör; Systemadministratör | 3 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY014) |
| FLY015 | Hittegods och försenat bagage | BagFinder (fiktiv) | Alla tre | Bagagesystem | Anna Sundqvist | K2-R2-T1 | Handläggare; Kundtjänst; Administratör | 2 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY015) |
| FLY016 | Frakt och cargo | CargoDesk (fiktiv) | Edsbyn | Integration | Dilan Barzani | K2-R3-T2 | Läsbehörighet; Fraktagent; Tull och kontroll; Administratör | 15 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY016) |
| FLY017 | Slotkoordinering | SlotSync (fiktiv) | Alla tre | Flyginformation och skyltning | Nikos Papadopoulos | K2-R3-T2 | Läsbehörighet; Slotkoordinator; Administratör | 5 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY017) |
| FLY018 | NOTAM och flyginformationstjänst (AIS) | NoticeHub (fiktiv) | Alla tre | Flyginformation och skyltning | Nikos Papadopoulos | K0-R3-T3 | Läsbehörighet; Utgivare; Administratör | 5 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY018) |
| FLY019 | Väderinformation (METAR/TAF) | SkyMet Display (fiktiv) | Alla tre | Flyginformation och skyltning | Daniel Dahl | K0-R3-T3 | Läsbehörighet; Meteorologiskt stöd; Administratör | 1 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY019) |
| FLY020 | Flygplatsens ledningscentral (APOC) | OpsView (fiktiv) | Edsbyn | Data, analys och AI | Ida Norberg | K2-R3-T3 | Läsbehörighet; Driftledare; Administratör | 15 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY020) |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | RescueAlert (fiktiv) | Alla tre | Passer- och säkerhetssystem | Johanna Holm | K2-R3-T3 | Larmoperatör; Räddningsledare; Systemadministratör | 15 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY021) |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | RadioBridge (fiktiv) | Alla tre | Nätverk och kommunikation | Ananya Patel | K3-R3-T3 | Användare; Gruppadministratör; Systemadministratör | 20 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY022) |
| FLY023 | Krisledning och beredskap | CrisisBoard (fiktiv) | Alla tre | IT-säkerhet | Karl Wallin | K3-R3-T3 | Läsbehörighet; Krisledningsgrupp; Administratör | 15 | Ja | [Beställ](https://omada.swedin.example/bestall/FLY023) |
| FLY024 | Avvikelserapportering (SMS) | SafeReport (fiktiv) | Alla tre | Ekonomi- och HR-system | Oskar Wiśniewski | K2-R3-T1 | Rapportör; Utredare; Flygsäkerhetschef; Administratör | 0 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY024) |
| FLY025 | Fågel- och viltrapportering | WildWatch (fiktiv) | Alla tre | Flyginformation och skyltning | Anna Hedlund | K0-R2-T2 | Rapportör; Handläggare; Administratör | 1 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY025) |
| FLY026 | Bullermätning och miljöövervakning | NoiseTrack (fiktiv) | Alla tre | Data, analys och AI | Dilan Rashid | K1-R3-T1 | Läsbehörighet; Miljöhandläggare; Administratör | 2 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY026) |
| FLY027 | Flygplatsavgifter och debitering | AeroBill (fiktiv) | Alla tre | Ekonomi- och HR-system | Karl Holm | K2-R3-T2 | Läsbehörighet; Debiteringshandläggare; Attestant; Administratör | 5 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY027) |
| FLY028 | Personalplanering markservice | ShiftPlanner (fiktiv) | Alla tre | Ekonomi- och HR-system | Gustav Sjöberg | K2-R2-T2 | Medarbetare; Schemaläggare; Chef; Administratör | 0 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY028) |
| FLY029 | Parkering och taxi | ParkFlow (fiktiv) | Alla tre | Integration | Dilan Barzani | K2-R2-T2 | Läsbehörighet; Kundtjänst; Administratör | 2 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY029) |
| FLY030 | Flygplatsstatistik och rapportering | AirStats (fiktiv) | Alla tre | Data, analys och AI | Ida Norberg | K1-R3-T1 | Läsare; Analytiker; Administratör | 1 | Nej | [Beställ](https://omada.swedin.example/bestall/FLY030) |

Beställningslänkarna går till den fiktiva Omada-portalen på domänen `swedin.example`, som är reserverad för exempel och aldrig leder till en verklig sida.
