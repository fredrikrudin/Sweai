# Nätverkszoner och säkerhet – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Påhittad nätverksarkitektur för SweDin Airports: vilka zoner som finns, vilka system som ligger i vilken zon, vilka flöden som är tillåtna mellan zonerna, ett fiktivt NAC-system och förslag på säkerhetstester. VLAN, IP-nät och MAC-adresser är påhittade.

- [PortWarden NAC – nätverksåtkomst och nivåer](PortWarden_NAC.md)
- [Förslag på säkerhetstester](Sakerhetstester.md)
- [Mall för klassning enligt LIS, säkerhetsskyddslagen och NIS2](Mall_klassning_LIS_SSL_NIS2.md)

All data finns som CSV i den här mappen, samlad i `Sakerhet.xlsx` och som egna blad i `02_Organisation_och_system.xlsx`. Systemlistorna (systemregister, flygsystem, externa appar och SaaS) har fått kolumnen *Zon*.

## Zoner

| Zon | Namn | VLAN | Nät (fiktivt) | Förtroende | Innehåll | Nås från |
| --- | --- | --- | --- | --- | --- | --- |
| INTERNET | Internet | – | – | Inget | Externa tjänster, leverantörsportaler och resenärer | – |
| DMZ | DMZ | 100–109 | 10.10.0.0/22 | Lågt | Tjänster som nås från internet: VPN-gateway, omvänd proxy, publika webbtjänster, flygbolagsportal och parkeringsbokning | INTERNET via brandvägg och WAF |
| MOLN | Moln (Microsoft 365, Azure och SaaS) | – | Azure-vnet 10.200.0.0/16 | Styrs av villkorlig åtkomst | Microsoft 365, Entra ID, Intune, ServiceNow, Workday och SaaS-tjänster | Alla zoner med användare, via villkorlig åtkomst |
| CLIENT | Klientnät | 200–239 | 10.20.0.0/16 | Medel | Hanterade datorer för anställda | VPN, MGMT (support) |
| VPN | Fjärråtkomst (VPN) | – | 10.100.0.0/16 | Medel | Anställda som arbetar hemifrån via SweDin Connect | INTERNET via VPN-gateway i DMZ |
| MOBIL | Mobilnät (wifi) | 300–309 | 10.80.0.0/16 | Medel | Tjänstemobiler, handdatorer och delade surfplattor | – |
| GUEST | Gästnät | 900 | 10.90.0.0/16 | Inget | Gäster, resenärer och privata enheter; bara internet | – |
| SERVER | Datacenter (verksamhetssystem) | 400–449 | 10.30.0.0/16 | Hög | Interna verksamhetsservrar: AD, SAP, integrationer, loggplattform | CLIENT, VPN, OP (begränsat) |
| OP | Operativt nät (flygplatsdrift) | 500–549 | 10.50.0.0/16 | Hög | Flygplatsdriftens system: AODB, FIDS, incheckning, bagageavstämning, A-CDM, APOC | CLIENT (bara OP-roller), SERVER (integration), IOT (displayer) |
| OT | OT och säkerhetsskydd | 600–649 | 10.60.0.0/16 | Mycket hög | Styrsystem och system med säkerhetsskydd: bagageanläggning, banbelysning, passer, video, bryggor, säkerhetskontroll, räddningslarm | Bara MGMT via hoppserver och OP via definierade gränssnitt |
| IOT | IoT och sensorer | 700–749 | 10.70.0.0/16 | Lågt | Skrivare, displayer, sensorer, mätare och fordonstranspondrar | Bara mot sin egen server eller molntjänst |
| MGMT | Administration | 50–59 | 10.40.0.0/22 | Högst | Administrationsgränssnitt, PAM, NAC, brandväggs- och nätverkshantering, backup | Bara via CyberArk-hoppserver med NAC-nivå 5 |

## Flöden mellan zonerna

Raden är källan och kolumnen målet. Allt som inte är markerat Ja eller Begränsat blockeras i brandväggen. Trafik inom en zon styrs av NAC-reglerna.

| Från \\ Till | INTERNET | DMZ | CLIENT | VPN | MOBIL | GUEST | SERVER | OP | OT | IOT | MGMT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| INTERNET | – | Ja (443) | Nej | Nej | Nej | Nej | Nej | Nej | Nej | Nej | Nej |
| DMZ | Nej | – | Nej | Nej | Nej | Nej | Begränsat | Begränsat (AirlineHub) | Nej | Nej | Nej |
| CLIENT | Ja (proxy) | Ja (443) | – | Nej | Nej | Nej | Ja | Bara OP-roller | Nej | Nej | Nej |
| VPN | Ja (split tunnel för M365) | Nej | Nej | – | Nej | Nej | Ja | Nej | Nej | Nej | Nej |
| MOBIL | Ja | Nej | Nej | Nej | – | Nej | Begränsat (appar) | Bara handdatorer (turnaround, avisning) | Nej | Nej | Nej |
| GUEST | Ja | Nej | Nej | Nej | Nej | – | Nej | Nej | Nej | Nej | Nej |
| SERVER | Begränsat (uppdateringar) | Nej | Nej | Nej | Nej | Nej | – | Begränsat (integration) | Nej | Nej | Nej |
| OP | Nej | Nej | Nej | Nej | Nej | Nej | Begränsat (integration) | – | Begränsat (definierade gränssnitt) | Ja (displayer, läsare) | Nej |
| OT | Nej | Nej | Nej | Nej | Nej | Nej | Nej | Begränsat (status och larm) | – | Nej | Nej |
| IOT | Bara egen molntjänst | Nej | Nej | Nej | Nej | Nej | Bara egen server | Bara FIDS-displayer | Nej | – | Nej |
| MGMT | Begränsat (leverantörsportaler) | Ja | Ja (support) | Nej | Nej | Nej | Ja | Ja | Ja (via hoppserver) | Ja | – |

## System per zon

| Zon | Antal system |
| --- | --- |
| INTERNET | 10 |
| DMZ | 3 |
| MOLN | 38 |
| CLIENT | 0 |
| VPN | 0 |
| MOBIL | 0 |
| GUEST | 0 |
| SERVER | 18 |
| OP | 17 |
| OT | 10 |
| IOT | 3 |
| MGMT | 10 |

### INTERNET – Internet (10 system)

- EXT001 Leverantörsportal incheckning
- EXT002 Leverantörsportal bagage
- EXT004 Europeisk flödesportal (nätverksdata)
- EXT005 Myndighetsportal för flygplatstillstånd
- EXT006 Väderleverantörens portal
- EXT008 Nätverksleverantörens portal
- EXT009 Hotinformation och CERT-portal
- EXT010 Leverantörsportal flygfältsbelysning
- EXT011 Bränsleleverantörens portal
- EXT015 Kartplattform för flygplatsen

### DMZ – DMZ (3 system)

- SYS014 Fjärrsupport
- FLY029 Parkering och taxi
- EXT003 Flygbolagsportal för samordning

### MOLN – Moln (Microsoft 365, Azure och SaaS) (38 system)

- SYS001 E-post och kalender
- SYS002 Teams
- SYS003 Intranät
- SYS004 Fillagring
- SYS006 AI-assistent
- SYS007 Katalogtjänst och identitet
- SYS011 Klienthantering
- SYS013 Mobilhantering iOS
- SYS015 Ärendehantering ITSM
- SYS016 Konfigurationsdatabas
- SYS017 Ändringshantering
- SYS018 Releasehantering
- SYS019 Händelse- och larmhantering
- SYS028 Molnplattform
- SYS031 Skydd för klienter och servrar
- SYS032 Säkerhetsövervakning (SIEM)
- SYS034 Informationsskydd
- SYS035 Utvecklingsplattform
- SYS036 Kodlagring
- SYS039 Molnintegration
- SYS040 Rapportering och analys
- SYS041 Dataplattform
- SYS042 AI-utvecklingsplattform
- SYS044 HR-system
- SYS045 Tidrapportering
- SYS046 E-handel och inköp
- SYS047 Arkitekturregister
- SYS048 Licenshantering
- SYS049 Upphandling och avtal
- EXT007 Molnleverantörens supportportal
- EXT012 Upphandlingsportal
- EXT013 Utbildningsportal flygplatssäkerhet
- EXT014 Kodplattform för leverantörer
- SAAS001 QueueCast
- SAAS002 CrewSync
- SAAS003 AeroForms
- SAAS004 TerminalChat
- SAAS005 VendorVault

### CLIENT – Klientnät (0 system)

- Inga system; zonen innehåller bara användarnas enheter

### VPN – Fjärråtkomst (VPN) (0 system)

- Inga system; zonen innehåller bara användarnas enheter

### MOBIL – Mobilnät (wifi) (0 system)

- Inga system; zonen innehåller bara användarnas enheter

### GUEST – Gästnät (0 system)

- Inga system; zonen innehåller bara användarnas enheter

### SERVER – Datacenter (verksamhetssystem) (18 system)

- SYS005 Dokumentation och wiki
- SYS008 Active Directory
- SYS009 Behörighetshantering (IGA)
- SYS012 Klienthantering on-prem
- SYS020 Applikationsövervakning
- SYS021 Loggplattform
- SYS037 Kodkvalitet
- SYS038 Integrationsplattform
- SYS043 Affärssystem
- FLY009 Körtillstånd flygsidan
- FLY015 Hittegods och försenat bagage
- FLY016 Frakt och cargo
- FLY023 Krisledning och beredskap
- FLY024 Avvikelserapportering (SMS)
- FLY025 Fågel- och viltrapportering
- FLY027 Flygplatsavgifter och debitering
- FLY028 Personalplanering markservice
- FLY030 Flygplatsstatistik och rapportering

### OP – Operativt nät (flygplatsdrift) (17 system)

- SYS050 Flygplatsdatabas (AODB)
- SYS051 Flyginformationsskyltning (FIDS)
- SYS052 Resursplanering gate och uppställningsplats
- SYS053 Samordnad beslutsdata (A-CDM)
- SYS054 Gemensamma incheckningsdiskar (CUPPS)
- SYS055 Självincheckning och bagagelämning
- SYS056 Bagageavstämning (BRS)
- FLY001 Banförhållanderapportering (RCR)
- FLY005 Turnaroundplanering
- FLY006 Avisningshantering
- FLY007 Bränsledepå och tankning
- FLY013 Boardingkortsläsare vid gate (BGR)
- FLY014 Högtalarsystem och utrop (PA)
- FLY017 Slotkoordinering
- FLY018 NOTAM och flyginformationstjänst (AIS)
- FLY019 Väderinformation (METAR/TAF)
- FLY020 Flygplatsens ledningscentral (APOC)

### OT – OT och säkerhetsskydd (10 system)

- SYS057 Styrsystem bagagehantering
- SYS058 Passersystem
- SYS059 Videoövervakning
- FLY002 Flygfältsbelysning (AGL)
- FLY003 Dockningssystem för flygplan (VDGS)
- FLY004 Styrsystem passagerarbryggor
- FLY010 Kortproduktion och ID-kort
- FLY011 Säkerhetskontroll, skannerhantering
- FLY021 Räddningstjänstens larmsystem (ARFF)
- FLY022 Radiokommunikation (Rakel-gränssnitt)

### IOT – IoT och sensorer (3 system)

- FLY008 Fordonsspårning flygsidan
- FLY012 Kömätning och passagerarflöde
- FLY026 Bullermätning och miljöövervakning

### MGMT – Administration (10 system)

- SYS010 Privilegierade konton (PAM)
- SYS022 Nätverksövervakning
- SYS023 Nätverkshantering
- SYS024 Nätverksåtkomstkontroll
- SYS025 Brandväggshantering
- SYS026 Trådlöst nätverk
- SYS027 Virtualisering
- SYS029 Säkerhetskopiering
- SYS030 Lagring
- SYS033 Sårbarhetsskanning

## Kolumner per fil

### `Zoner.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Zon | Nätverkszon där systemet finns (se sakerhet/README.md) |
| Namn | För- och efternamn (fiktivt) |
| VLAN | Fiktivt VLAN |
| Nät (fiktivt) | Fiktivt IP-nät |
| Förtroende | Zonens förtroendenivå |
| Innehåll | Vad zonen innehåller |
| Nås från | Varifrån zonen får nås |

### `System_per_zon.csv`

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| System | Systemets namn |
| Produkt | Produkt eller fiktivt produktnamn |
| Zon | Nätverkszon där systemet finns (se sakerhet/README.md) |

### `Flodesmatris.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Från \ Till | Källzon (rad) |
| INTERNET | Flöde till zonen INTERNET |
| DMZ | Flöde till zonen DMZ |
| CLIENT | Flöde till zonen CLIENT |
| VPN | Flöde till zonen VPN |
| MOBIL | Flöde till zonen MOBIL |
| GUEST | Flöde till zonen GUEST |
| SERVER | Flöde till zonen SERVER |
| OP | Flöde till zonen OP |
| OT | Flöde till zonen OT |
| IOT | Flöde till zonen IOT |
| MGMT | Flöde till zonen MGMT |

### `NAC_nivaer.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Nivå | Nivå 0–5 i PortWarden NAC |
| Namn | För- och efternamn (fiktivt) |
| Krav | Krav för nivån |
| Autentisering | Hur enheten autentiseras |
| MFA | MFA-metod enligt roll |
| Åtkomst | Vilka zoner och VLAN nivån ger |
| Typiska enheter | Exempel på enheter på nivån |

### `NAC_regler.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Regel | Regelns ID eller namn |
| Namn | För- och efternamn (fiktivt) |
| Villkor | Villkor som ska vara uppfyllda |
| NAC-nivå | Nivå i PortWarden NAC |
| Resultat | VLAN och åtkomstlista |
| Kommentar | Kommentar |

### `Natverksenheter.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Enhets-ID | Enhetens ID |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Plats | Flygplats |
| Zon | Nätverkszon där systemet finns (se sakerhet/README.md) |
| VLAN | Fiktivt VLAN |
| Autentisering | Hur enheten autentiseras |
| NAC-nivå | Nivå i PortWarden NAC |
| System | Systemets namn |
| MAC-adress (fiktiv) | Fiktiv MAC-adress |
| Status | Aktuell status |
| Avvikelse | Avsiktligt fel för test, med förväntad åtgärd |

### `Sakerhetstester.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Test-ID | Testets ID |
| Område | Testområde |
| Test | Vad som testas |
| Testdata | Testdata som används |
| Förväntat resultat | Förväntat utfall |
| Kontroll | Kontroll i ISO/IEC 27001:2022 Annex A eller lag |

