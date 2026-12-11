# Rollbeskrivning – Trafikledare flygsida – Ledningscentral (APOC)

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Trafikledare flygsida |
| Organisation | Verksamheten |
| Enhet eller avdelning | Ledningscentral (APOC) |
| Grupp | Ledningscentral (APOC) |
| Rapporterar till | Chef ledningscentral (Håkan Gustafsson) |
| Antal i testdatan | 4 |
| Placering | Edsbyn (4) |
| Kostnadsställe | KS-5160 (4) |

## Syfte

Leder trafiken av fordon och personal på flygsidan.

## Huvuduppgifter

- Ger tillstånd för fordon på manöverområdet
- Följer fordon i fordonsspårningen
- Samordnar med tornet
- Rapporterar banförhållanden

## Kompetens och krav

- Utbildning för trafikledning på flygsidan
- Radiocertifikat
- Kunskap om flygsidans regler
- Skiftvana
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
| FLY008 | Fordonsspårning flygsidan | Trafikledare flygsida | Rollbehörighet | IOT | 15 | Ja |
| FLY001 | Banförhållanderapportering (RCR) | Rapportör banpersonal | Rollbehörighet | OP | 5 | Nej |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Användare | Rollbehörighet | OT | 20 | Ja |
| FLY019 | Väderinformation (METAR/TAF) | Läsbehörighet | Rollbehörighet | OP | 1 | Nej |
| SYS050 | Flygplatsdatabas (AODB) | Läsbehörighet | Rollbehörighet | OP | 15 | Ja |

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (4)) |
| Utrustning | Delad dator på arbetsplatsen och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (4)) |
| Mobiltyp i testdatan | iOS (3), Android (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | – |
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
| Dator | 4 – Användare och enhet | NAC-02 (CLIENT-OP) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |

Zoner som rollen behöver nå: IOT, MOLN, OP, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (4). VPN-profil: – (4). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Terminal landsida
- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (4); registerkontroll: Genomförd (3), Uppföljning pågår (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V006 | Olle Bäckström | olle.backstrom@swedin.flyg |
| V007 | Gizem Yıldız | gizem.yldz@swedin.flyg |
| V010 | Grzegorz Krawczyk | grzegorz.krawczyk@swedin.flyg |
| V012 | Omid Rahimi | omid.rahimi@swedin.flyg |

