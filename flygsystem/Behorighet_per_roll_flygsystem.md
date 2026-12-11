# Behörighet per roll – flygsystem

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Vilka av de 30 flygsystemen varje IT-grupp behöver, utöver behörigheterna i `02_Organisation_och_system.xlsx`. Grupper som inte finns med här behöver bara grundbehörigheterna.

Samma data finns som `Behorighet_per_roll_flygsystem.csv`.

| Roll (grupp) | System | Behörighetsroll | Typ | Ledtid | Säkerhetsprövning |
| --- | --- | --- | --- | --- | --- |
| Alla i IT | FLY024 Avvikelserapportering (SMS) | Rapportör | Grundbehörighet | 0 | Nej |
| Alla i IT | FLY028 Personalplanering markservice | Medarbetare | Grundbehörighet | 0 | Nej |
| Servicedesk (1st line) | FLY013 Boardingkortsläsare vid gate (BGR) | Supporttekniker | Rollbehörighet | 5 | Nej |
| Servicedesk (1st line) | FLY014 Högtalarsystem och utrop (PA) | Utropare | Rollbehörighet | 3 | Nej |
| Servicedesk (1st line) | FLY024 Avvikelserapportering (SMS) | Rapportör | Rollbehörighet | 0 | Nej |
| Teknisk support i terminal | FLY013 Boardingkortsläsare vid gate (BGR) | Supporttekniker | Rollbehörighet | 5 | Nej |
| Teknisk support i terminal | FLY003 Dockningssystem för flygplan (VDGS) | Läsbehörighet | Rollbehörighet | 7 | Nej |
| Teknisk support i terminal | FLY004 Styrsystem passagerarbryggor | Underhållstekniker | Rollbehörighet | 7 | Nej |
| Teknisk support i terminal | FLY014 Högtalarsystem och utrop (PA) | Systemadministratör | Rollbehörighet | 3 | Nej |
| Teknisk support i terminal | FLY009 Körtillstånd flygsidan | Sökande | Rollbehörighet | 2 | Nej |
| Driftcentral 24/7 | FLY020 Flygplatsens ledningscentral (APOC) | Driftledare | Rollbehörighet | 15 | Ja |
| Driftcentral 24/7 | FLY001 Banförhållanderapportering (RCR) | Läsbehörighet | Rollbehörighet | 5 | Nej |
| Driftcentral 24/7 | FLY018 NOTAM och flyginformationstjänst (AIS) | Läsbehörighet | Rollbehörighet | 5 | Nej |
| Driftcentral 24/7 | FLY019 Väderinformation (METAR/TAF) | Läsbehörighet | Rollbehörighet | 1 | Nej |
| Driftcentral 24/7 | FLY021 Räddningstjänstens larmsystem (ARFF) | Larmoperatör | Rollbehörighet | 15 | Ja |
| Nätverk och kommunikation | FLY008 Fordonsspårning flygsidan | Administratör | Rollbehörighet | 15 | Ja |
| Nätverk och kommunikation | FLY022 Radiokommunikation (Rakel-gränssnitt) | Systemadministratör | Rollbehörighet | 20 | Ja |
| Nätverk och kommunikation | FLY009 Körtillstånd flygsidan | Sökande | Rollbehörighet | 2 | Nej |
| Flyginformation och skyltning | FLY017 Slotkoordinering | Administratör | Rollbehörighet | 5 | Nej |
| Flyginformation och skyltning | FLY018 NOTAM och flyginformationstjänst (AIS) | Administratör | Rollbehörighet | 5 | Nej |
| Flyginformation och skyltning | FLY005 Turnaroundplanering | Administratör | Rollbehörighet | 3 | Nej |
| Flyginformation och skyltning | FLY001 Banförhållanderapportering (RCR) | Systemadministratör | Rollbehörighet | 5 | Nej |
| Flyginformation och skyltning | FLY019 Väderinformation (METAR/TAF) | Administratör | Rollbehörighet | 1 | Nej |
| Incheckning och gate | FLY013 Boardingkortsläsare vid gate (BGR) | Administratör | Rollbehörighet | 5 | Nej |
| Incheckning och gate | FLY003 Dockningssystem för flygplan (VDGS) | Systemadministratör | Rollbehörighet | 7 | Nej |
| Incheckning och gate | FLY004 Styrsystem passagerarbryggor | Systemadministratör | Rollbehörighet | 7 | Nej |
| Incheckning och gate | FLY009 Körtillstånd flygsidan | Sökande | Rollbehörighet | 2 | Nej |
| Bagagesystem | FLY015 Hittegods och försenat bagage | Administratör | Rollbehörighet | 2 | Nej |
| Bagagesystem | FLY009 Körtillstånd flygsidan | Sökande | Rollbehörighet | 2 | Nej |
| Passer- och säkerhetssystem | FLY010 Kortproduktion och ID-kort | Systemadministratör | Rollbehörighet | 20 | Ja |
| Passer- och säkerhetssystem | FLY011 Säkerhetskontroll, skannerhantering | Systemadministratör | Rollbehörighet | 20 | Ja |
| Passer- och säkerhetssystem | FLY002 Flygfältsbelysning (AGL) | Systemadministratör | Rollbehörighet | 20 | Ja |
| Passer- och säkerhetssystem | FLY009 Körtillstånd flygsidan | Administratör | Rollbehörighet | 2 | Nej |
| Passer- och säkerhetssystem | FLY021 Räddningstjänstens larmsystem (ARFF) | Systemadministratör | Rollbehörighet | 15 | Ja |
| Integration | FLY007 Bränsledepå och tankning | Administratör | Rollbehörighet | 5 | Nej |
| Integration | FLY016 Frakt och cargo | Administratör | Rollbehörighet | 15 | Ja |
| Integration | FLY029 Parkering och taxi | Administratör | Rollbehörighet | 2 | Nej |
| Data, analys och AI | FLY030 Flygplatsstatistik och rapportering | Administratör | Rollbehörighet | 1 | Nej |
| Data, analys och AI | FLY012 Kömätning och passagerarflöde | Administratör | Rollbehörighet | 2 | Nej |
| Data, analys och AI | FLY020 Flygplatsens ledningscentral (APOC) | Administratör | Rollbehörighet | 15 | Ja |
| Data, analys och AI | FLY026 Bullermätning och miljöövervakning | Administratör | Rollbehörighet | 2 | Nej |
| Ekonomi- och HR-system | FLY027 Flygplatsavgifter och debitering | Administratör | Rollbehörighet | 5 | Nej |
| Ekonomi- och HR-system | FLY028 Personalplanering markservice | Administratör | Rollbehörighet | 3 | Nej |
| Ekonomi- och HR-system | FLY024 Avvikelserapportering (SMS) | Administratör | Rollbehörighet | 3 | Nej |
| IT-säkerhet | FLY023 Krisledning och beredskap | Administratör | Rollbehörighet | 15 | Ja |
| IT-säkerhet | FLY022 Radiokommunikation (Rakel-gränssnitt) | Användare | Rollbehörighet | 20 | Ja |
| IT-säkerhet | FLY011 Säkerhetskontroll, skannerhantering | Övervakning | Rollbehörighet | 20 | Ja |

## Kolumner

| Kolumn | Beskrivning |
| --- | --- |
| Roll (grupp) | IT-grupp som rollen gäller |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| System | Systemets namn |
| Behörighetsroll | Rollen i systemet |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Beställs via | Hur behörigheten beställs |
| Ledtid (dagar) | Ledtid i arbetsdagar från beställning till behörighet |
| Kräver säkerhetsprövning | Om behörigheten kräver säkerhetsprövning (Ja/Nej) |
| Beställningslänk | Fiktiv länk till beställning i Omada |
