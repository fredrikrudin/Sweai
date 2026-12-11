# Rollbeskrivning – Mobilitetsspecialist – Mobila enheter

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Mobilitetsspecialist |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Användarservice |
| Grupp | Mobila enheter |
| Rapporterar till | Teamledare (Nikola Petrović) |
| Antal i testdatan | 3 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4250 (3) |

## Syfte

Ansvarar för tjänstemobiler, surfplattor och handdatorer.

## Huvuduppgifter

- Hanterar iOS och Android i Intune
- Förbereder och lämnar ut enheter
- Hanterar handdatorer för markservice
- Felsöker appar och certifikat på mobiler

## Kompetens och krav

- Erfarenhet av mobilhantering (MDM)
- Kunskap om Intune, Apple Business Manager och Android Enterprise
- Kunskap om certifikat
- Serviceinriktad

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-MOB | Rollpaket Mobila enheter | Rollpaket | Chef och systemägare | Nej | 3 |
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
| SYS013 | Mobilhantering iOS | Administratör | Rollbehörighet | MOLN | 3 | Nej |
| SYS011 | Klienthantering | Intune-administratör | Rollbehörighet | MOLN | 3 | Nej |
| SYS014 | Fjärrsupport | Supporttekniker | Rollbehörighet | DMZ | 2 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

**Längsta ledtid:** 3 arbetsdagar. Chefen beställer senast 5 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (3)) |
| Utrustning | Bärbar dator, tjänstemobil och testenheter (iOS, Android, Zebra) |
| MFA | Authenticator + nyckel (passkey) (i testdatan: Authenticator + nyckel (passkey) (3)) |
| Mobiltyp i testdatan | iOS (3) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT013 Utbildningsportal flygplatssäkerhet |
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

Zoner som rollen behöver nå: DMZ, MOLN, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Hemma 2 dagar/vecka (2), Nej (1). VPN-profil: Kontor (2), – (1). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Ingen (3); registerkontroll: Ej aktuell (3). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P052 | Johan Engström | johan.engstrom@swedin.flyg |
| P053 | Selam Tesfaye | selam.tesfaye@swedin.flyg |
| P054 | Lucía Herrera | lucia.herrera@swedin.flyg |

