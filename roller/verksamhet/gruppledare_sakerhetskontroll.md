# Rollbeskrivning – Gruppledare säkerhetskontroll – Säkerhetskontroll

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Gruppledare säkerhetskontroll |
| Organisation | Verksamheten |
| Enhet eller avdelning | Säkerhetskontroll |
| Grupp | Säkerhetskontroll |
| Rapporterar till | Chef säkerhetskontroll (Tobias Nilsson) |
| Antal i testdatan | 8 |
| Placering | Edsbyn (4), Öregrund (3), Bohus (1) |
| Kostnadsställe | KS-5200 (8) |

## Syfte

Leder ett skift i säkerhetskontrollen.

## Huvuduppgifter

- Fördelar personal mellan banor
- Hanterar avvikelser och svåra situationer
- Följer kö och prognos
- Rapporterar till chefen

## Kompetens och krav

- Certifiering som säkerhetskontrollant
- Erfarenhet som kontrollant
- Ledarförmåga
- Godkänd bakgrundskontroll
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
| FLY011 | Säkerhetskontroll, skannerhantering | Gruppledare | Rollbehörighet | OT | 20 | Ja |
| FLY012 | Kömätning och passagerarflöde | Läsbehörighet | Rollbehörighet | IOT | 2 | Nej |
| FLY028 | Personalplanering markservice | Schemaläggare | Rollbehörighet | SERVER | 0 | Nej |
| SYS045 | Tidrapportering | Attestant | Chefsbehörighet | MOLN | 0 | Nej |

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 F3 – webb- och mobilappar, ingen installerad Office (i testdatan: Microsoft 365 F3 (8)) |
| Utrustning | Delad dator på arbetsplatsen och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (8)) |
| Mobiltyp i testdatan | iOS (7), Android (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät |
| Externa appar | – |
| SaaS-tjänster | QueueCast (SAAS001), CrewSync (SAAS002) |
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

Zoner som rollen behöver nå: IOT, MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (8). VPN-profil: – (8). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Terminal landsida
- Säkerhetsbegränsat område (luftsida)

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (8); registerkontroll: Genomförd (7), Pågår (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V016 | Mats Gustafsson | mats.gustafsson@swedin.flyg |
| V019 | Farid Hosseini | farid.hosseini@swedin.flyg |
| V020 | Amina Hersi | amina.hersi@swedin.flyg |
| V023 | Farid Rahimi | farid.rahimi@swedin.flyg |
| V024 | Håkan Hägglund | hakan.hagglund@swedin.flyg |
| V025 | Therese Dahlgren | therese.dahlgren@swedin.flyg |
| V029 | Andreas Dahlgren | andreas.dahlgren@swedin.flyg |
| V030 | Rana Nasser | rana.nasser@swedin.flyg |

