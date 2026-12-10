# Rollbeskrivning – Systemutvecklare – Utveckling

> Fiktiv rollbeskrivning för SweDin Airports. Allt är påhittat och används som testdata.

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Systemutvecklare |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Verksamhetssystem |
| Grupp | Utveckling |
| Rapporterar till | Gruppchef (Yasmin Rahman) |
| Antal i testdatan | 4 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4330 (4) |

## Syfte

Utvecklar SweDins egna appar och tjänster.

## Huvuduppgifter

- Utvecklar och testar kod
- Granskar kod och följer säker utveckling
- Driftsätter med CI/CD
- Förvaltar egna appar

## Kompetens och krav

- Erfarenhet av C#, TypeScript eller Python
- Kunskap om Git och CI/CD
- Kunskap om säker kod (OWASP)
- Erfarenhet av Azure

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-DEV | Rollpaket Utveckling | Rollpaket | Chef | Nej | 3 |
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
| SYS035 | Utvecklingsplattform | Basic | Rollbehörighet | MOLN | 1 | Nej |
| SYS036 | Kodlagring | Utvecklare | Rollbehörighet | MOLN | 1 | Nej |
| SYS037 | Kodkvalitet | Användare | Rollbehörighet | SERVER | 1 | Nej |
| SYS028 | Molnplattform | Contributor | Rollbehörighet | MOLN | 3 | Nej |
| SYS018 | Releasehantering | Läsbehörighet | Rollbehörighet | MOLN | 1 | Nej |

**Längsta ledtid:** 3 arbetsdagar. Chefen beställer senast 5 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (4)) |
| Utrustning | Bärbar dator med utvecklarprestanda (Lenovo ThinkPad P16s) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (4)) |
| Mobiltyp i testdatan | iOS (4) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT014 Kodplattform för leverantörer, EXT013 Utbildningsportal flygplatssäkerhet |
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

I testdatan: Nej (2), Hemma 2 dagar/vecka (2). VPN-profil: – (2), Kontor (2). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Ingen (4); registerkontroll: Ej aktuell (4). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P127 | Sara Bergström | sara.bergstrom@swedin.flyg |
| P129 | Martin Lindqvist | martin.lindqvist@swedin.flyg |
| P131 | Niklas Falk | niklas.falk@swedin.flyg |
| P133 | Magnus Sjöberg | magnus.sjoberg@swedin.flyg |

