# Rollbeskrivning – Systemförvaltare – Ekonomi- och HR-system

> Fiktiv rollbeskrivning för SweDin Airports. Allt är påhittat och används som testdata.

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Systemförvaltare |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Verksamhetssystem |
| Grupp | Ekonomi- och HR-system |
| Rapporterar till | Teamledare (Ida Westerlund) |
| Antal i testdatan | 4 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4150 (4) |

## Syfte

syfte

## Huvuduppgifter

- u
- p
- p
- g

## Kompetens och krav

- k
- o
- m
- p

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-EKHR | Rollpaket Ekonomi- och HR-system | Rollpaket | Chef och systemägare | Nej | 5 |
| PKG-T-VPN | Tillägg distansarbete (VPN) | Tilläggspaket | Chef | Nej | 1 |

Flygplatspaket (PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH) beställs efter placering. Se [behörighetspaket](../../behorighetspaket/README.md).

### System och behörighetsroller

| ID | System | Behörighetsroll | Typ | Zon | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- | --- | --- |
| SYS001 | E-post och kalender | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS002 | Teams | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS003 | Intranät | Läsare | Grundbehörighet | MOLN | 0 | Nej |
| SYS004 | Fillagring | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS007 | Katalogtjänst och identitet | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS044 | HR-system | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS015 | Ärendehantering ITSM | Agent (ITIL) | Grundbehörighet | MOLN | 0 | Nej |
| SYS005 | Dokumentation och wiki | Läsare | Grundbehörighet | SERVER | 1 | Nej |
| SYS009 | Behörighetshantering (IGA) | Beställare | Grundbehörighet | SERVER | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Rapportör | Grundbehörighet | SERVER | 0 | Nej |
| FLY028 | Personalplanering markservice | Medarbetare | Grundbehörighet | SERVER | 0 | Nej |
| SYS043 | Affärssystem | Basis-administratör | Rollbehörighet | SERVER | 5 | Nej |
| SYS044 | HR-system | HR-administratör | Rollbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Administratör | Rollbehörighet | MOLN | 0 | Nej |
| SYS046 | E-handel och inköp | Administratör | Rollbehörighet | MOLN | 2 | Nej |
| FLY027 | Flygplatsavgifter och debitering | Administratör | Rollbehörighet | SERVER | 5 | Nej |
| FLY028 | Personalplanering markservice | Administratör | Rollbehörighet | SERVER | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Administratör | Rollbehörighet | SERVER | 0 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

**Längsta ledtid:** 5 arbetsdagar. Chefen beställer senast 7 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (4)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (4)) |
| Mobiltyp i testdatan | Android (2), iOS (2) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT005 Myndighetsportal för flygplatstillstånd, EXT011 Bränsleleverantörens portal, EXT013 Utbildningsportal flygplatssäkerhet |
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

