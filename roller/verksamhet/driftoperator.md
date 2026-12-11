# Rollbeskrivning – Driftoperatör – Driftcentral 24/7

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Driftoperatör |
| Organisation | Verksamheten |
| Enhet eller avdelning | Ledningscentral (APOC) |
| Grupp | Driftcentral 24/7 |
| Rapporterar till | Gruppchef (Hao Li) |
| Antal i testdatan | 11 |
| Placering | Edsbyn (11) |
| Kostnadsställe | KS-5160 (11) |

## Syfte

Övervakar IT och flygplatssystem dygnet runt och gör första åtgärd vid larm.

## Huvuduppgifter

- Övervakar larm och tjänster
- Gör första åtgärd enligt driftinstruktioner
- Larmar beredskap och leverantörer
- Informerar APOC och flygplatsernas driftledare vid störningar
- Dokumenterar händelser i ServiceNow

## Kompetens och krav

- Erfarenhet av drift eller övervakning
- Kunskap om ITIL
- Förmåga att arbeta skift
- Lugn under press
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-DC | Rollpaket Driftcentral 24/7 | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 15 |
| PKG-T-JOUR | Tillägg jour och beredskap | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 15 |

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
| SYS019 | Händelse- och larmhantering | Operatör | Rollbehörighet | MOLN | 2 | Nej |
| SYS020 | Applikationsövervakning | Operatör | Rollbehörighet | SERVER | 2 | Nej |
| SYS021 | Loggplattform | Sökanvändare | Rollbehörighet | SERVER | 3 | Nej |
| SYS022 | Nätverksövervakning | Operatör | Rollbehörighet | MGMT | 3 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | Rollbehörighet | MOLN | 2 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | Rollbehörighet | OP | 5 | Nej |
| FLY020 | Flygplatsens ledningscentral (APOC) | Driftledare | Rollbehörighet | OP | 15 | Ja |
| FLY001 | Banförhållanderapportering (RCR) | Läsbehörighet | Rollbehörighet | OP | 5 | Nej |
| FLY018 | NOTAM och flyginformationstjänst (AIS) | Läsbehörighet | Rollbehörighet | OP | 5 | Nej |
| FLY019 | Väderinformation (METAR/TAF) | Läsbehörighet | Rollbehörighet | OP | 1 | Nej |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Larmoperatör | Rollbehörighet | OT | 15 | Ja |

Gruppen Driftcentral 24/7 flyttades från IT-avdelningen till verksamheten (avdelning Ledningscentral (APOC)). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 15 arbetsdagar. Chefen beställer senast 17 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (11)) |
| Utrustning | Fast arbetsplats med flera skärmar i driftcentralen, bärbar dator för beredskap och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (11)) |
| Mobiltyp i testdatan | iOS (8), Android (3) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT003 Flygbolagsportal för samordning, EXT006 Väderleverantörens portal, EXT008 Nätverksleverantörens portal |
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

Zoner som rollen behöver nå: MGMT, MOLN, OP, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (11). VPN-profil: – (11). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor
- Tekniska utrymmen

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (10), Ingen (1); registerkontroll: Genomförd (6), Pågår (2), Uppföljning pågår (2), Ej aktuell (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P079 | Linnea Dahl | linnea.dahl@swedin.flyg |
| P080 | Karin Hedlund | karin.hedlund@swedin.flyg |
| P081 | Camila Muñoz | camila.munoz@swedin.flyg |
| P082 | Martin Hedlund | martin.hedlund@swedin.flyg |
| P083 | Anders Forsberg | anders.forsberg@swedin.flyg |
| P084 | Oskar Hellberg | oskar.hellberg@swedin.flyg |
| P085 | Per Hedlund | per.hedlund@swedin.flyg |
| P086 | Anna Lindqvist | anna.lindqvist@swedin.flyg |
| P087 | Yasmin Khalil | yasmin.khalil@swedin.flyg |
| P088 | Lin Zhang | lin.zhang@swedin.flyg |
| P089 | Rebwar Rashid | rebwar.rashid@swedin.flyg |

