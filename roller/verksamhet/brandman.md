# Rollbeskrivning – Brandman – Räddningstjänst

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Brandman |
| Organisation | Verksamheten |
| Enhet eller avdelning | Räddningstjänst |
| Grupp | Räddningstjänst |
| Rapporterar till | Räddningschef (Leyla Rahimi) |
| Antal i testdatan | 4 |
| Placering | Edsbyn (2), Bohus (1), Öregrund (1) |
| Kostnadsställe | KS-5180 (4) |

## Syfte

Gör räddningsinsatser vid flygplatsen.

## Huvuduppgifter

- Larmas vid olyckor och tillbud
- Kontrollerar fordon och utrustning
- Övar regelbundet
- Rapporterar i checklistor

## Kompetens och krav

- Utbildning i skydd mot olyckor
- Körkort C
- Fysisk förmåga
- Körtillstånd för flygsidan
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
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Larmoperatör | Rollbehörighet | OT | 15 | Ja |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Användare | Rollbehörighet | OT | 20 | Ja |

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 F3 – webb- och mobilappar, ingen installerad Office (i testdatan: Microsoft 365 F3 (4)) |
| Utrustning | Delad dator i brandstationen, robust surfplatta i fordonet och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (4)) |
| Mobiltyp i testdatan | iOS (4) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät |
| Externa appar | – |
| SaaS-tjänster | AeroForms (SAAS003), CrewSync (SAAS002) |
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
| Handdator eller surfplatta | 3 – Hanterad enhet | NAC-05 (MOBIL, även OP) | Enhetscertifikat från Intune |

Zoner som rollen behöver nå: MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (4). VPN-profil: – (4). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (4); registerkontroll: Genomförd (3), Uppföljning pågår (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V032 | Ulla Hedman | ulla.hedman@swedin.flyg |
| V033 | Jari Hämäläinen | jari.hamalainen@swedin.flyg |
| V034 | Ulf Ek | ulf.ek@swedin.flyg |
| V040 | Jesper Viklund | jesper.viklund@swedin.flyg |

