# Rollbeskrivning – Gruppchef – Flyginformation och skyltning

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Gruppchef |
| Organisation | Verksamheten |
| Enhet eller avdelning | Flygplatssystem |
| Grupp | Flyginformation och skyltning |
| Rapporterar till | Chef flygplatssystem (Elin Åkesson) |
| Antal i testdatan | 1 |
| Placering | Edsbyn (1) |
| Kostnadsställe | KS-5230 (1) |

## Syfte

Leder gruppen Flyginformation och skyltning, som ansvarar för AODB, FIDS, resursplanering och A-CDM. Har personal-, budget- och arbetsmiljöansvar och ser till att gruppen levererar enligt avtalade servicenivåer.

## Huvuduppgifter

- Planerar bemanning, kompetens och schema i gruppen
- Attesterar behörighetsbeställningar för gruppens medarbetare i Omada
- Följer upp ärenden, servicenivåer och risker och rapporterar till enhetschefen
- Leder introduktion av nyanställda och utser fadder
- Deltar i CAB och i större incidenter som rör gruppens system

## Kompetens och krav

- Erfarenhet av ledarskap i IT-verksamhet
- God kunskap om gruppens område: AODB, FIDS, resursplanering och A-CDM
- ITIL Foundation
- Grundkunskap om LIS, säkerhetsskyddslagen och NIS2
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-FIS | Rollpaket Flyginformation och skyltning | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 15 |
| PKG-T-JOUR | Tillägg jour och beredskap | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 15 |
| PKG-T-CHEF | Tillägg chef | Tilläggspaket | Chef | Nej | 2 |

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
| SYS050 | Flygplatsdatabas (AODB) | Systemadministratör | Rollbehörighet | OP | 15 | Ja |
| SYS051 | Flyginformationsskyltning (FIDS) | Systemadministratör | Rollbehörighet | OP | 5 | Nej |
| SYS052 | Resursplanering gate och uppställningsplats | Systemadministratör | Rollbehörighet | OP | 5 | Nej |
| SYS053 | Samordnad beslutsdata (A-CDM) | Systemadministratör | Rollbehörighet | OP | 15 | Ja |
| SYS038 | Integrationsplattform | Läsbehörighet | Rollbehörighet | SERVER | 3 | Nej |
| FLY017 | Slotkoordinering | Administratör | Rollbehörighet | OP | 5 | Nej |
| FLY018 | NOTAM och flyginformationstjänst (AIS) | Administratör | Rollbehörighet | OP | 5 | Nej |
| FLY005 | Turnaroundplanering | Administratör | Rollbehörighet | OP | 3 | Nej |
| FLY001 | Banförhållanderapportering (RCR) | Systemadministratör | Rollbehörighet | OP | 5 | Nej |
| FLY019 | Väderinformation (METAR/TAF) | Administratör | Rollbehörighet | OP | 1 | Nej |
| SYS009 | Behörighetshantering (IGA) | Attestant | Chefsbehörighet | SERVER | 0 | Nej |
| SYS044 | HR-system | Chef | Chefsbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Attestant | Chefsbehörighet | MOLN | 0 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Gruppen Flyginformation och skyltning flyttades från IT-avdelningen till verksamheten (avdelning Flygplatssystem). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 15 arbetsdagar. Chefen beställer senast 17 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (1)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator + nyckel (passkey) (i testdatan: Authenticator + nyckel (passkey) (1)) |
| Mobiltyp i testdatan | iOS (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT003 Flygbolagsportal för samordning, EXT004 Europeisk flödesportal (nätverksdata), EXT006 Väderleverantörens portal |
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

Zoner som rollen behöver nå: MOLN, OP, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (1). VPN-profil: – (1). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsbegränsat område (luftsida)

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (1); registerkontroll: Genomförd (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P091 | Rahul Reddy | rahul.reddy@swedin.flyg |

