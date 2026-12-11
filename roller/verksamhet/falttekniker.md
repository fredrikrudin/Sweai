# Rollbeskrivning – Fälttekniker – Teknisk support i terminal

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Fälttekniker |
| Organisation | Verksamheten |
| Enhet eller avdelning | Teknik och fastighet |
| Grupp | Teknisk support i terminal |
| Rapporterar till | Gruppchef (Aino Virtanen) |
| Antal i testdatan | 6 |
| Placering | Edsbyn (6) |
| Kostnadsställe | KS-5210 (6) |

## Syfte

Ger teknisk support på plats i terminaler, vid gate och på flygsidan.

## Huvuduppgifter

- Åtgärdar fel på incheckningsdiskar, kiosker, skrivare och skärmar
- Byter utrustning och kopplar in nätverk
- Stödjer bryggor och dockningssystem på första nivå
- Rapporterar och dokumenterar i ServiceNow
- Arbetar nära flygbolag och markpersonal

## Kompetens och krav

- Teknisk utbildning eller erfarenhet av IT-support
- Körtillstånd för flygsidan eller förmåga att ta det
- Kunskap om skrivare och kringutrustning
- Kan arbeta under tidspress
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-TERM | Rollpaket Teknisk support i terminal | Rollpaket | Chef och systemägare | Nej | 7 |
| PKG-T-FLYGSIDA | Tillägg flygsidan | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 20 |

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
| SYS014 | Fjärrsupport | Supporttekniker | Rollbehörighet | DMZ | 2 | Nej |
| SYS054 | Gemensamma incheckningsdiskar (CUPPS) | Supporttekniker | Rollbehörighet | OP | 7 | Nej |
| SYS055 | Självincheckning och bagagelämning | Supporttekniker | Rollbehörighet | OP | 7 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | Rollbehörighet | OP | 5 | Nej |
| SYS011 | Klienthantering | Helpdeskoperatör | Rollbehörighet | MOLN | 3 | Nej |
| FLY013 | Boardingkortsläsare vid gate (BGR) | Supporttekniker | Rollbehörighet | OP | 5 | Nej |
| FLY003 | Dockningssystem för flygplan (VDGS) | Läsbehörighet | Rollbehörighet | OT | 7 | Nej |
| FLY004 | Styrsystem passagerarbryggor | Underhållstekniker | Rollbehörighet | OT | 7 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Systemadministratör | Rollbehörighet | OP | 3 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | Rollbehörighet | SERVER | 2 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Gruppen Teknisk support i terminal flyttades från IT-avdelningen till verksamheten (avdelning Teknik och fastighet). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (6)) |
| Utrustning | Bärbar dator (robust), tjänstemobil och handdator för felanmälan |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (6)) |
| Mobiltyp i testdatan | iOS (6) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT001 Leverantörsportal incheckning |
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

Zoner som rollen behöver nå: DMZ, MOLN, OP, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (6). VPN-profil: – (6). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (6); registerkontroll: Genomförd (5), Uppföljning pågår (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P045 | Dragan Jovanović | dragan.jovanovic@swedin.flyg |
| P046 | Anan Pham | anan.pham@swedin.flyg |
| P047 | Linh Nguyen | linh.nguyen@swedin.flyg |
| P048 | Johanna Björk | johanna.bjork@swedin.flyg |
| P049 | Sanjay Patel | sanjay.patel@swedin.flyg |
| P050 | Amra Kovačević | amra.kovacevic@swedin.flyg |

