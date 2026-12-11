# Rollbeskrivning – Dataskyddsombud (DPO) – Dataskydd

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Dataskyddsombud (DPO) |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Stab |
| Grupp | Dataskydd |
| Rapporterar till | IT-chef (CIO) (Maria Holm) |
| Antal i testdatan | 1 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4360 (1) |

## Syfte

Är SweDins dataskyddsombud enligt artikel 37–39 i dataskyddsförordningen. Placeras organisatoriskt på IT men rapporterar i dataskyddsfrågor direkt till högsta ledningen och får inte ta emot instruktioner om hur uppgifterna ska utföras.

## Huvuduppgifter

- Övervakar att SweDin följer dataskyddsförordningen och interna regler
- Ger råd om konsekvensbedömningar (DPIA) och om nya system och AI-tjänster
- Granskar registret över behandlingar och personuppgiftsbiträdesavtal
- Är kontaktperson för IMY och för registrerade
- Följer upp personuppgiftsincidenter och bedömer anmälan till IMY inom 72 timmar

## Kompetens och krav

- Juristexamen eller motsvarande erfarenhet av dataskydd
- Djup kunskap om dataskyddsförordningen och dataskyddslagen
- Förståelse för IT och informationssäkerhet
- Integritet och självständighet

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-DPO | Rollpaket Dataskydd | Rollpaket | Chef och systemägare | Nej | 3 |
| PKG-T-KRIS | Tillägg krisledning | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 20 |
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
| SYS034 | Informationsskydd | Granskare | Rollbehörighet | MOLN | 3 | Nej |
| SYS049 | Upphandling och avtal | Läsbehörighet | Rollbehörighet | MOLN | 2 | Nej |
| SYS047 | Arkitekturregister | Läsare | Rollbehörighet | MOLN | 1 | Nej |
| SYS021 | Loggplattform | Sökanvändare | Rollbehörighet | SERVER | 3 | Nej |
| SYS040 | Rapportering och analys | Läsare | Rollbehörighet | MOLN | 1 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Utredare | Rollbehörighet | SERVER | 0 | Nej |

Säkerhetsprövning krävs bara för den som får PKG-T-KRIS (tillägg krisledning).

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (1)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator + nyckel (passkey) (i testdatan: Authenticator + nyckel (passkey) (1)) |
| Mobiltyp i testdatan | iOS (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT005 Myndighetsportal för flygplatstillstånd, EXT013 Utbildningsportal flygplatssäkerhet |
| SaaS-tjänster | VendorVault (SAAS005) |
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

I testdatan: Hemma 2 dagar/vecka (1). VPN-profil: Kontor (1). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Säkerhetsklass 3 (1); registerkontroll: Genomförd (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P154 | Farah Siddiqui | farah.siddiqui@swedin.flyg |

