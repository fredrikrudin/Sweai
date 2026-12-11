# Rollbeskrivning – Systemförvaltare – Incheckning och gate

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Systemförvaltare |
| Organisation | Verksamheten |
| Enhet eller avdelning | Flygplatssystem |
| Grupp | Incheckning och gate |
| Rapporterar till | Gruppchef (Magnus Khalil) |
| Antal i testdatan | 2 |
| Placering | Edsbyn (2) |
| Kostnadsställe | KS-5230 (2) |

## Syfte

Förvaltar system i gruppen Incheckning och gate (CUPPS, självincheckning, boardingkortsläsare och bryggor). Är kontaktperson mot verksamheten och leverantören och ansvarar för att systemet är dokumenterat, klassat och fungerar.

## Huvuduppgifter

- Planerar och leder förvaltningen tillsammans med verksamhetens förvaltningsledare
- Beställer och följer upp ändringar, releaser och uppgraderingar hos leverantören
- Håller systemdokumentation, klassning enligt LIS och behörighetsroller aktuella
- Godkänner behörighetsbeställningar som systemförvaltare och gör årlig omprövning
- Är andra linjens stöd för servicedesk och driftcentral

## Kompetens och krav

- Erfarenhet av systemförvaltning, gärna enligt pm3
- Kunskap om CUPPS, självincheckning, boardingkortsläsare och bryggor
- Kunskap om LIS-klassning och behörighetsstyrning
- Förmåga att samordna leverantörer och verksamhet
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-GATE | Rollpaket Incheckning och gate | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 15 |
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
| SYS054 | Gemensamma incheckningsdiskar (CUPPS) | Plattformsadministratör | Rollbehörighet | OP | 7 | Nej |
| SYS055 | Självincheckning och bagagelämning | Administratör | Rollbehörighet | OP | 7 | Nej |
| SYS050 | Flygplatsdatabas (AODB) | Läsbehörighet | Rollbehörighet | OP | 15 | Ja |
| SYS056 | Bagageavstämning (BRS) | Läsbehörighet | Rollbehörighet | OP | 15 | Ja |
| FLY013 | Boardingkortsläsare vid gate (BGR) | Administratör | Rollbehörighet | OP | 5 | Nej |
| FLY003 | Dockningssystem för flygplan (VDGS) | Systemadministratör | Rollbehörighet | OT | 7 | Nej |
| FLY004 | Styrsystem passagerarbryggor | Systemadministratör | Rollbehörighet | OT | 7 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | Rollbehörighet | SERVER | 2 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Gruppen Incheckning och gate flyttades från IT-avdelningen till verksamheten (avdelning Flygplatssystem). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (2)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator + nyckel (passkey) (i testdatan: Authenticator + nyckel (passkey) (2)) |
| Mobiltyp i testdatan | iOS (2) |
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

Zoner som rollen behöver nå: MOLN, OP, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (2). VPN-profil: – (2). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (2); registerkontroll: Genomförd (2). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P099 | Hanna Virtanen | hanna.virtanen@swedin.flyg |
| P101 | Elin Holm | elin.holm@swedin.flyg |

