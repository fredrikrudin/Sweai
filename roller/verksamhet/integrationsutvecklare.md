# Rollbeskrivning – Integrationsutvecklare – Integration

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Integrationsutvecklare |
| Organisation | Verksamheten |
| Enhet eller avdelning | Digitalisering och verksamhetssystem |
| Grupp | Integration |
| Rapporterar till | Teamledare (Shirin Farahani) |
| Antal i testdatan | 4 |
| Placering | Edsbyn (4) |
| Kostnadsställe | KS-5240 (4) |

## Syfte

Bygger och förvaltar integrationer mellan system och med partner.

## Huvuduppgifter

- Utvecklar API och flöden i integrationsplattformen
- Bygger integrationer i Azure
- Övervakar och felsöker flöden
- Dokumenterar gränssnitt

## Kompetens och krav

- Erfarenhet av integration
- Kunskap om REST, meddelandeköer och XML/JSON
- Kunskap om Azure Logic Apps
- Kunskap om flygplatsstandarder som AIDX är meriterande
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-INT | Rollpaket Integration | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 15 |
| PKG-T-VPN | Tillägg distansarbete (VPN) | Tilläggspaket | Chef | Nej | 1 |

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
| SYS038 | Integrationsplattform | Utvecklare | Rollbehörighet | SERVER | 3 | Nej |
| SYS039 | Molnintegration | Logic App Contributor | Rollbehörighet | MOLN | 3 | Nej |
| SYS028 | Molnplattform | Reader | Rollbehörighet | MOLN | 3 | Nej |
| SYS036 | Kodlagring | Utvecklare | Rollbehörighet | MOLN | 1 | Nej |
| SYS035 | Utvecklingsplattform | Basic | Rollbehörighet | MOLN | 1 | Nej |
| FLY007 | Bränsledepå och tankning | Administratör | Rollbehörighet | OP | 5 | Nej |
| FLY016 | Frakt och cargo | Administratör | Rollbehörighet | SERVER | 15 | Ja |
| FLY029 | Parkering och taxi | Administratör | Rollbehörighet | DMZ | 2 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Gruppen Integration flyttades från IT-avdelningen till verksamheten (avdelning Digitalisering och verksamhetssystem). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 15 arbetsdagar. Chefen beställer senast 17 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (4)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (4)) |
| Mobiltyp i testdatan | iOS (3), Android (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT007 Molnleverantörens supportportal, EXT011 Bränsleleverantörens portal, EXT014 Kodplattform för leverantörer |
| SaaS-tjänster | CrewSync (SAAS002), AeroForms (SAAS003), TerminalChat (SAAS004) |
| Ärenden och beställningar | ServiceNow (it.swedin.flyg) och Omada (omada.swedin.flyg) |

## Åtkomst

### Konton

| Konto | Behov |
| --- | --- |
| Användarkonto | `fornamn.efternamn@swedin.flyg` i Entra ID |
| Adminkonto | Ja för den som har administratörsroll (1 av 4 i testdatan har ett), med Entra ID P1 |
| Villkorlig åtkomst | MFA alltid, kompatibel enhet krävs för Microsoft 365, FIDO2 krävs för adminkonton |

### Nätverk och NAC

| Enhet | Nivå i PortWarden NAC | Regel | Krav |
| --- | --- | --- | --- |
| Dator | 4 – Användare och enhet | NAC-02 (CLIENT-OP) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |
| Adminkonto via hoppserver | 5 – Privilegierad | NAC-01 (MGMT) | Allt på nivå 4 plus SG-Adm-konton och FIDO2 |

Zoner som rollen behöver nå: DMZ, MOLN, OP, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Hemma 2 dagar/vecka (3), Hemma 3–4 dagar/vecka (1). VPN-profil: Kontor (4). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (3), Ingen (1); registerkontroll: Genomförd (3), Ej aktuell (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P122 | Viktor Heikkinen | viktor.heikkinen@swedin.flyg |
| P123 | Dilan Barzani | dilan.barzani@swedin.flyg |
| P124 | Sara Rahman | sara.rahman@swedin.flyg |
| P125 | Camilla Engström | camilla.engstrom@swedin.flyg |

