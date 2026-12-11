# Rollbeskrivning – Styrkeledare – Räddningstjänst

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Styrkeledare |
| Organisation | Verksamheten |
| Enhet eller avdelning | Räddningstjänst |
| Grupp | Räddningstjänst |
| Rapporterar till | Räddningschef (Leyla Rahimi) |
| Antal i testdatan | 6 |
| Placering | Edsbyn (3), Bohus (2), Öregrund (1) |
| Kostnadsställe | KS-5180 (6) |

## Syfte

Leder räddningsstyrkan under ett skift och vid insatser.

## Huvuduppgifter

- Leder insatser tills räddningschefen tar över
- Fördelar uppgifter i styrkan
- Följer upp övningar
- Rapporterar insatser

## Kompetens och krav

- Styrkeledarutbildning
- Erfarenhet som brandman
- Ledarskap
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
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Räddningsledare | Rollbehörighet | OT | 15 | Ja |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Användare | Rollbehörighet | OT | 20 | Ja |
| SYS045 | Tidrapportering | Attestant | Chefsbehörighet | MOLN | 0 | Nej |

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 F3 – webb- och mobilappar, ingen installerad Office (i testdatan: Microsoft 365 F3 (6)) |
| Utrustning | Delad dator på arbetsplatsen och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (6)) |
| Mobiltyp i testdatan | iOS (4), Android (2) |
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

Zoner som rollen behöver nå: MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (6). VPN-profil: – (6). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (6); registerkontroll: Genomförd (5), Uppföljning pågår (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V035 | Mateo Sepúlveda | mateo.sepulveda@swedin.flyg |
| V036 | Cecilia Dahlgren | cecilia.dahlgren@swedin.flyg |
| V037 | Tobias Ek | tobias.ek@swedin.flyg |
| V038 | Serkan Doğan | serkan.dogan@swedin.flyg |
| V039 | Tobias Karlsson | tobias.karlsson@swedin.flyg |
| V041 | Björn Wallgren | bjorn.wallgren@swedin.flyg |

