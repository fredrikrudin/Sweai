# Rollbeskrivning – Dataanalytiker – Data, analys och AI

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Dataanalytiker |
| Organisation | Verksamheten |
| Enhet eller avdelning | Digitalisering och verksamhetssystem |
| Grupp | Data, analys och AI |
| Rapporterar till | Gruppchef (Dawit Haile) |
| Antal i testdatan | 2 |
| Placering | Edsbyn (2) |
| Kostnadsställe | KS-5240 (2) |

## Syfte

Tar fram rapporter och analyser för verksamheten.

## Huvuduppgifter

- Bygger rapporter i Power BI
- Analyserar passagerarflöden och punktlighet
- Tar fram statistik till myndigheter
- Stödjer verksamheten med analyser

## Kompetens och krav

- Erfarenhet av analys
- Power BI och SQL
- Förståelse för flygplatsdrift
- Pedagogisk
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-DATA | Rollpaket Data, analys och AI | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 15 |
| PKG-T-AI | Tillägg AI och Copilot | Tilläggspaket | Chef | Nej | 3 |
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
| SYS040 | Rapportering och analys | Arbetsyteadministratör | Rollbehörighet | MOLN | 1 | Nej |
| SYS041 | Dataplattform | Dataingenjör | Rollbehörighet | MOLN | 3 | Nej |
| SYS042 | AI-utvecklingsplattform | Utvecklare | Rollbehörighet | MOLN | 3 | Nej |
| SYS006 | AI-assistent | Licensierad användare | Rollbehörighet | MOLN | 2 | Nej |
| SYS036 | Kodlagring | Utvecklare | Rollbehörighet | MOLN | 1 | Nej |
| FLY030 | Flygplatsstatistik och rapportering | Administratör | Rollbehörighet | SERVER | 1 | Nej |
| FLY012 | Kömätning och passagerarflöde | Administratör | Rollbehörighet | IOT | 2 | Nej |
| FLY020 | Flygplatsens ledningscentral (APOC) | Administratör | Rollbehörighet | OP | 15 | Ja |
| FLY026 | Bullermätning och miljöövervakning | Administratör | Rollbehörighet | IOT | 2 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Gruppen Data, analys och AI flyttades från IT-avdelningen till verksamheten (avdelning Digitalisering och verksamhetssystem). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 15 arbetsdagar. Chefen beställer senast 17 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (2)) |
| Utrustning | Bärbar dator med utvecklarprestanda (Lenovo ThinkPad P16s) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (2)) |
| Mobiltyp i testdatan | iOS (2) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT014 Kodplattform för leverantörer |
| SaaS-tjänster | QueueCast (SAAS001) |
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
| Dator | 4 – Användare och enhet | NAC-02 (CLIENT-OP) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |

Zoner som rollen behöver nå: IOT, MOLN, OP, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (1), Hemma 3–4 dagar/vecka (1). VPN-profil: – (1), Kontor (1). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Ingen (2); registerkontroll: Ej aktuell (2). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P136 | Linnea Holm | linnea.holm@swedin.flyg |
| P139 | Ida Norberg | ida.norberg@swedin.flyg |

