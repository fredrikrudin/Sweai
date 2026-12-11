# Rollbeskrivning – Kundvärd – Terminal och kundservice

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Kundvärd |
| Organisation | Verksamheten |
| Enhet eller avdelning | Terminal och kundservice |
| Grupp | Terminal och kundservice |
| Rapporterar till | Chef terminal och kundservice (Birgitta Norlin) |
| Antal i testdatan | 6 |
| Placering | Edsbyn (2), Öregrund (2), Bohus (2) |
| Kostnadsställe | KS-5220 (6) |

## Syfte

Hjälper resenärer i terminalen.

## Huvuduppgifter

- Svarar på frågor och visar vägen
- Hjälper till vid självincheckning
- Hanterar hittegods
- Svarar i kundchatten

## Kompetens och krav

- Serviceerfarenhet
- Svenska och engelska
- Lugn i stressade lägen
- Gärna fler språk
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
| FLY015 | Hittegods och försenat bagage | Kundtjänst | Rollbehörighet | SERVER | 2 | Nej |
| FLY029 | Parkering och taxi | Kundtjänst | Rollbehörighet | DMZ | 2 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Utropare | Rollbehörighet | OP | 3 | Nej |

**Längsta ledtid:** 3 arbetsdagar. Chefen beställer senast 5 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 F3 – webb- och mobilappar, ingen installerad Office (i testdatan: Microsoft 365 F3 (6)) |
| Utrustning | Delad dator vid informationsdisken och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (6)) |
| Mobiltyp i testdatan | iOS (6) |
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

Zoner som rollen behöver nå: DMZ, MOLN, OP, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (6). VPN-profil: – (6). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Terminal landsida
- Säkerhetsbegränsat område (luftsida)

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Ingen (6); registerkontroll: Ej aktuell (6). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V043 | Golnar Rahimi | golnar.rahimi@swedin.flyg |
| V044 | David Bäckström | david.backstrom@swedin.flyg |
| V046 | Hanna Hedman | hanna.hedman@swedin.flyg |
| V049 | Yusuf Hersi | yusuf.hersi@swedin.flyg |
| V052 | Lisa Isaksson | lisa.isaksson@swedin.flyg |
| V054 | Åsa Isaksson | asa.isaksson@swedin.flyg |

