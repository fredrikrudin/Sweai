# Rollbeskrivning – Testare – Utveckling

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Testare |
| Organisation | Verksamheten |
| Enhet eller avdelning | Digitalisering och verksamhetssystem |
| Grupp | Utveckling |
| Rapporterar till | Gruppchef (Yasmin Rahman) |
| Antal i testdatan | 3 |
| Placering | Edsbyn (3) |
| Kostnadsställe | KS-5240 (3) |

## Syfte

Testar system och appar inför release.

## Huvuduppgifter

- Planerar och genomför tester
- Automatiserar regressionstester
- Rapporterar fel
- Använder testdata, till exempel den här datamängden

## Kompetens och krav

- Erfarenhet av test
- Kunskap om testautomatisering
- ISTQB är meriterande
- Noggrannhet

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-DEV | Rollpaket Utveckling | Rollpaket | Chef | Nej | 3 |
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
| SYS035 | Utvecklingsplattform | Basic | Rollbehörighet | MOLN | 1 | Nej |
| SYS036 | Kodlagring | Utvecklare | Rollbehörighet | MOLN | 1 | Nej |
| SYS037 | Kodkvalitet | Användare | Rollbehörighet | SERVER | 1 | Nej |
| SYS028 | Molnplattform | Contributor | Rollbehörighet | MOLN | 3 | Nej |
| SYS018 | Releasehantering | Läsbehörighet | Rollbehörighet | MOLN | 1 | Nej |

Gruppen Utveckling flyttades från IT-avdelningen till verksamheten (avdelning Digitalisering och verksamhetssystem). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 3 arbetsdagar. Chefen beställer senast 5 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (3)) |
| Utrustning | Bärbar dator med utvecklarprestanda (Lenovo ThinkPad P16s) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (3)) |
| Mobiltyp i testdatan | iOS (2), Android (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT014 Kodplattform för leverantörer |
| SaaS-tjänster | – |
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

I testdatan: Nej (2), Hemma 2 dagar/vecka (1). VPN-profil: – (2), Kontor (1). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Ingen (3); registerkontroll: Ej aktuell (3). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P128 | Fredrik Hedlund | fredrik.hedlund@swedin.flyg |
| P130 | Arash Tehrani | arash.tehrani@swedin.flyg |
| P132 | Shirin Karimi | shirin.karimi@swedin.flyg |

