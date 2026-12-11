# Rollbeskrivning – Avtals- och leverantörsansvarig – Styrning och leverantörer

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Avtals- och leverantörsansvarig |
| Organisation | Verksamheten |
| Enhet eller avdelning | Ekonomi |
| Grupp | Styrning och leverantörer |
| Rapporterar till | Chef styrning och leverantörer (Ulrika Laaksonen) |
| Antal i testdatan | 2 |
| Placering | Edsbyn (2) |
| Kostnadsställe | KS-5100 (2) |

## Syfte

Ansvarar för IT-avtal och uppföljning av leverantörer.

## Huvuduppgifter

- Förvaltar avtal och följer upp leveranser
- Leder leverantörsmöten
- Gör riskbedömning av leverantörer i VendorVault
- Stödjer upphandlingar och säkerhetsskyddsavtal

## Kompetens och krav

- Erfarenhet av avtal och upphandling
- Kunskap om LOU
- Kunskap om säkerhetsskyddsavtal
- God förhandlingsförmåga

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-GOV | Rollpaket Styrning och leverantörer | Rollpaket | Chef | Nej | 5 |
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
| SYS048 | Licenshantering | Licensanalytiker | Rollbehörighet | MOLN | 2 | Nej |
| SYS049 | Upphandling och avtal | Handläggare | Rollbehörighet | MOLN | 2 | Nej |
| SYS046 | E-handel och inköp | Attestant | Rollbehörighet | MOLN | 2 | Nej |
| SYS043 | Affärssystem | Attestant | Rollbehörighet | SERVER | 5 | Nej |

Gruppen Styrning och leverantörer flyttades från IT-avdelningen till verksamheten (avdelning Ekonomi). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 5 arbetsdagar. Chefen beställer senast 7 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (2)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (2)) |
| Mobiltyp i testdatan | iOS (2) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT012 Upphandlingsportal |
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

I testdatan: Nej (1), Hemma 2 dagar/vecka (1). VPN-profil: – (1), Kontor (1). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Säkerhetsklass 3 (1), Ingen (1); registerkontroll: Genomförd (1), Ej aktuell (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P017 | Ida Björk | ida.bjork@swedin.flyg |
| P018 | Oskar Sundqvist | oskar.sundqvist@swedin.flyg |

