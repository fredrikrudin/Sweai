# Rollbeskrivning – Systemförvaltare – Ekonomi- och HR-system

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Systemförvaltare |
| Organisation | Verksamheten |
| Enhet eller avdelning | Digitalisering och verksamhetssystem |
| Grupp | Ekonomi- och HR-system |
| Rapporterar till | Teamledare (Ida Westerlund) |
| Antal i testdatan | 4 |
| Placering | Edsbyn (4) |
| Kostnadsställe | KS-5240 (4) |

## Syfte

Förvaltar system i gruppen Ekonomi- och HR-system (affärssystem, HR, tid, inköp och debitering). Är kontaktperson mot verksamheten och leverantören och ansvarar för att systemet är dokumenterat, klassat och fungerar.

## Huvuduppgifter

- Planerar och leder förvaltningen tillsammans med verksamhetens förvaltningsledare
- Beställer och följer upp ändringar, releaser och uppgraderingar hos leverantören
- Håller systemdokumentation, klassning enligt LIS och behörighetsroller aktuella
- Godkänner behörighetsbeställningar som systemförvaltare och gör årlig omprövning
- Är andra linjens stöd för servicedesk och driftcentral

## Kompetens och krav

- Erfarenhet av systemförvaltning, gärna enligt pm3
- Kunskap om affärssystem, HR, tid, inköp och debitering
- Kunskap om LIS-klassning och behörighetsstyrning
- Förmåga att samordna leverantörer och verksamhet

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-EKHR | Rollpaket Ekonomi- och HR-system | Rollpaket | Chef och systemägare | Nej | 5 |
| PKG-T-VPN | Tillägg distansarbete (VPN) | Tilläggspaket | Chef | Nej | 1 |

Flygplatspaket (PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH) beställs efter placering. Se [behörighetspaket](../../behorighetspaket/README.md).

### System och behörighetsroller

| ID | System | Behörighetsroll | Typ | Zon | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- | --- | --- |
| SYS001 | E-post och kalender | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS002 | Teams | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS003 | Intranät | Läsare | Grundbehörighet | MOLN | 0 | Nej |
| SYS007 | Katalogtjänst och identitet | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS015 | Ärendehantering ITSM | Självservice | Grundbehörighet | MOLN | 0 | Nej |
| SYS044 | HR-system | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS009 | Behörighetshantering (IGA) | Beställare | Grundbehörighet | SERVER | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Rapportör | Grundbehörighet | SERVER | 0 | Nej |
| SYS043 | Affärssystem | Basis-administratör | Rollbehörighet | SERVER | 5 | Nej |
| SYS044 | HR-system | HR-administratör | Rollbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Administratör | Rollbehörighet | MOLN | 0 | Nej |
| SYS046 | E-handel och inköp | Administratör | Rollbehörighet | MOLN | 2 | Nej |
| FLY027 | Flygplatsavgifter och debitering | Administratör | Rollbehörighet | SERVER | 5 | Nej |
| FLY028 | Personalplanering markservice | Administratör | Rollbehörighet | SERVER | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Administratör | Rollbehörighet | SERVER | 0 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Gruppen Ekonomi- och HR-system flyttades från IT-avdelningen till verksamheten (avdelning Digitalisering och verksamhetssystem). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 5 arbetsdagar. Chefen beställer senast 7 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (4)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (4)) |
| Mobiltyp i testdatan | Android (2), iOS (2) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT005 Myndighetsportal för flygplatstillstånd, EXT011 Bränsleleverantörens portal |
| SaaS-tjänster | CrewSync (SAAS002) |
| Ärenden och beställningar | ServiceNow (it.swedin.flyg) och Omada (omada.swedin.flyg) |

## Åtkomst

### Konton

| Konto | Behov |
| --- | --- |
| Användarkonto | `fornamn.efternamn@swedin.flyg` i Entra ID |
| Adminkonto | Nej |
| Villkorlig åtkomst | MFA alltid, kompatibel enhet krävs för Microsoft 365 |

### Nätverk och NAC

| Enhet | Nivå i PortWarden NAC | Regel | Krav |
| --- | --- | --- | --- |
| Dator | 4 – Användare och enhet | NAC-03 (CLIENT) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |

Zoner som rollen behöver nå: MOLN, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (2), Hemma 2 dagar/vecka (1), Hemma 3–4 dagar/vecka (1). VPN-profil: – (2), Kontor (2). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Ingen (4); registerkontroll: Ej aktuell (4). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P117 | Gustav Sjöberg | gustav.sjoberg@swedin.flyg |
| P118 | Matilda Lundgren | matilda.lundgren@swedin.flyg |
| P119 | Oskar Wiśniewski | oskar.wisniewski@swedin.flyg |
| P120 | Karl Holm | karl.holm@swedin.flyg |

