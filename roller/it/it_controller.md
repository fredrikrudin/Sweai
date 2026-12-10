# Rollbeskrivning – IT-controller – Styrning och leverantörer

> Fiktiv rollbeskrivning för SweDin Airports. Allt är påhittat och används som testdata.

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | IT-controller |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Stab |
| Grupp | Styrning och leverantörer |
| Rapporterar till | Chef styrning och leverantörer (Ulrika Laaksonen) |
| Antal i testdatan | 2 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4310 (2) |

## Syfte

Följer upp IT:s ekonomi och tar fram underlag för budget och prognoser.

## Huvuduppgifter

- Gör budget, prognoser och månadsuppföljning
- Fördelar IT-kostnader på kostnadsställen
- Analyserar avvikelser
- Stödjer cheferna i ekonomifrågor

## Kompetens och krav

- Ekonomiutbildning
- Erfarenhet av controlling
- Goda kunskaper i Excel och Power BI
- Kunskap om affärssystem

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-GOV | Rollpaket Styrning och leverantörer | Rollpaket | Chef | Nej | 5 |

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
| SYS048 | Licenshantering | Licensanalytiker | Rollbehörighet | MOLN | 2 | Nej |
| SYS049 | Upphandling och avtal | Handläggare | Rollbehörighet | MOLN | 2 | Nej |
| SYS046 | E-handel och inköp | Attestant | Rollbehörighet | MOLN | 2 | Nej |
| SYS043 | Affärssystem | Attestant | Rollbehörighet | SERVER | 5 | Nej |

**Längsta ledtid:** 5 arbetsdagar. Chefen beställer senast 7 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (2)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (2)) |
| Mobiltyp i testdatan | Android (1), iOS (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT012 Upphandlingsportal, EXT013 Utbildningsportal flygplatssäkerhet |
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

I testdatan: Nej (2). VPN-profil: – (2). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Ingen (2); registerkontroll: Ej aktuell (2). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P015 | Yousef Mansour | yousef.mansour@swedin.flyg |
| P016 | Burak Aydin | burak.aydin@swedin.flyg |

