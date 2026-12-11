# Rollbeskrivning – Informationsvärd – Terminal och kundservice

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Informationsvärd |
| Organisation | Verksamheten |
| Enhet eller avdelning | Terminal och kundservice |
| Grupp | Terminal och kundservice |
| Rapporterar till | Chef terminal och kundservice (Birgitta Norlin) |
| Antal i testdatan | 4 |
| Placering | Edsbyn (3), Bohus (1) |
| Kostnadsställe | KS-5220 (4) |

## Syfte

Ger information till resenärer vid disk, i högtalare och i chatt.

## Huvuduppgifter

- Gör utrop
- Uppdaterar information vid störningar
- Svarar i chatten
- Hjälper resenärer

## Kompetens och krav

- Serviceerfarenhet
- Tydlig röst och språkkunskaper
- Kunskap om flygplatsen
- Lugn
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

Verksamheten har ännu inga behörighetspaket i Omada. Varje system beställs för sig, se *Kända luckor* i README.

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
| FLY014 | Högtalarsystem och utrop (PA) | Utropare | Rollbehörighet | OP | 3 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | Rollbehörighet | OP | 5 | Nej |
| FLY015 | Hittegods och försenat bagage | Kundtjänst | Rollbehörighet | SERVER | 2 | Nej |

**Längsta ledtid:** 5 arbetsdagar. Chefen beställer senast 7 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 F3 – webb- och mobilappar, ingen installerad Office (i testdatan: Microsoft 365 F3 (4)) |
| Utrustning | Delad dator vid informationsdisken och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (4)) |
| Mobiltyp i testdatan | iOS (4) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät |
| Externa appar | – |
| SaaS-tjänster | TerminalChat (SAAS004), CrewSync (SAAS002) |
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

Zoner som rollen behöver nå: MOLN, OP, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (4). VPN-profil: – (4). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Terminal landsida
- Säkerhetsbegränsat område (luftsida)

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Ingen (4); registerkontroll: Ej aktuell (4). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V045 | Stefan Hägglund | stefan.hagglund@swedin.flyg |
| V048 | Andreas Hedman | andreas.hedman@swedin.flyg |
| V050 | Sofie Forsman | sofie.forsman@swedin.flyg |
| V051 | Jenny Karlsson | jenny.karlsson@swedin.flyg |

