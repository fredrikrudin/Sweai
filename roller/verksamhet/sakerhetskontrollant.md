# Rollbeskrivning – Säkerhetskontrollant – Säkerhetskontroll

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Säkerhetskontrollant |
| Organisation | Verksamheten |
| Enhet eller avdelning | Säkerhetskontroll |
| Grupp | Säkerhetskontroll |
| Rapporterar till | Chef säkerhetskontroll (Tobias Nilsson) |
| Antal i testdatan | 9 |
| Placering | Öregrund (4), Edsbyn (4), Bohus (1) |
| Kostnadsställe | KS-5200 (9) |

## Syfte

Kontrollerar passagerare, personal och bagage innan de går in i säkerhetsbegränsat område.

## Huvuduppgifter

- Kontrollerar handbagage i röntgen
- Genomsöker personer
- Hanterar förbjudna föremål
- Rapporterar avvikelser

## Kompetens och krav

- Certifiering som säkerhetskontrollant
- Godkänd bakgrundskontroll
- Serviceförmåga
- Noggrannhet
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
| FLY011 | Säkerhetskontroll, skannerhantering | Kontrollant | Rollbehörighet | OT | 20 | Ja |
| FLY028 | Personalplanering markservice | Medarbetare | Rollbehörighet | SERVER | 0 | Nej |

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 F3 – webb- och mobilappar, ingen installerad Office (i testdatan: Microsoft 365 F3 (9)) |
| Utrustning | Delad station i kontrollen och tjänstemobil (CrewSync) |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (9)) |
| Mobiltyp i testdatan | iOS (6), Android (3) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät |
| Externa appar | – |
| SaaS-tjänster | CrewSync (SAAS002) |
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

I testdatan: Nej (9). VPN-profil: – (9). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Terminal landsida
- Säkerhetsbegränsat område (luftsida)

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (9); registerkontroll: Genomförd (8), Uppföljning pågår (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V014 | Mahad Hersi | mahad.hersi@swedin.flyg |
| V015 | Rafał Krawczyk | rafal.krawczyk@swedin.flyg |
| V017 | Golnar Hosseini | golnar.hosseini@swedin.flyg |
| V018 | Khaled Hussein | khaled.hussein@swedin.flyg |
| V021 | Björn Hedman | bjorn.hedman@swedin.flyg |
| V022 | Cecilia Ek | cecilia.ek@swedin.flyg |
| V026 | Grzegorz Mazur | grzegorz.mazur@swedin.flyg |
| V027 | Lisa Karlsson | lisa.karlsson@swedin.flyg |
| V028 | Somchai Bui | somchai.bui@swedin.flyg |

