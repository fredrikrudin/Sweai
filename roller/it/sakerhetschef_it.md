# Rollbeskrivning – Säkerhetschef IT – IT-säkerhet

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Säkerhetschef IT |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Stab |
| Grupp | IT-säkerhet |
| Rapporterar till | IT-chef (CIO) (Maria Holm) |
| Antal i testdatan | 1 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4180 (1) |

## Syfte

Leder IT-säkerhetsgruppen och ansvarar för informationssäkerhet, säkerhetsskydd inom IT och säkerhetsövervakning.

## Huvuduppgifter

- Ansvarar för ledningssystemet för informationssäkerhet (LIS) och riskanalyser
- Leder arbetet med säkerhetsskyddsanalys och säkerhetsskyddad upphandling inom IT
- Är kontaktperson för incidentrapportering enligt NIS2 till CERT-SE och Transportstyrelsen
- Leder SOC och säkerhetstester
- Rapporterar säkerhetsläget till IT-chefen och säkerhetschefen i verksamheten

## Kompetens och krav

- Erfarenhet av informationssäkerhet, gärna CISSP eller CISM
- Kunskap om ISO/IEC 27001, säkerhetsskyddslagen och NIS2
- Erfarenhet av incidenthantering
- Placering i säkerhetsklass 2
- Säkerhetsprövning och placering i säkerhetsklass 2 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-SEC | Rollpaket IT-säkerhet | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 20 |
| PKG-T-KRIS | Tillägg krisledning | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 20 |
| PKG-T-CHEF | Tillägg chef | Tilläggspaket | Chef | Nej | 2 |

Flygplatspaket (PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH) beställs efter placering. Se [behörighetspaket](../../behorighetspaket/README.md).

### System och behörighetsroller

| ID | System | Behörighetsroll | Typ | Zon | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- | --- | --- |
| SYS001 | E-post och kalender | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS002 | Teams | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS003 | Intranät | Läsare | Grundbehörighet | MOLN | 0 | Nej |
| SYS004 | Fillagring | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS007 | Katalogtjänst och identitet | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS044 | HR-system | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS015 | Ärendehantering ITSM | Agent (ITIL) | Grundbehörighet | MOLN | 0 | Nej |
| SYS005 | Dokumentation och wiki | Läsare | Grundbehörighet | SERVER | 1 | Nej |
| SYS009 | Behörighetshantering (IGA) | Beställare | Grundbehörighet | SERVER | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Rapportör | Grundbehörighet | SERVER | 0 | Nej |
| FLY028 | Personalplanering markservice | Medarbetare | Grundbehörighet | SERVER | 0 | Nej |
| SYS032 | Säkerhetsövervakning (SIEM) | Responder | Rollbehörighet | MOLN | 7 | Ja |
| SYS031 | Skydd för klienter och servrar | Säkerhetsadministratör | Rollbehörighet | MOLN | 3 | Nej |
| SYS033 | Sårbarhetsskanning | Skanningsoperatör | Rollbehörighet | MGMT | 5 | Ja |
| SYS034 | Informationsskydd | Granskare | Rollbehörighet | MOLN | 3 | Nej |
| SYS021 | Loggplattform | Power user | Rollbehörighet | SERVER | 3 | Nej |
| FLY023 | Krisledning och beredskap | Administratör | Rollbehörighet | SERVER | 15 | Ja |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Användare | Rollbehörighet | OT | 20 | Ja |
| FLY011 | Säkerhetskontroll, skannerhantering | Övervakning | Rollbehörighet | OT | 20 | Ja |
| SYS009 | Behörighetshantering (IGA) | Attestant | Chefsbehörighet | SERVER | 0 | Nej |
| SYS044 | HR-system | Chef | Chefsbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Attestant | Chefsbehörighet | MOLN | 0 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (1)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (1)) |
| Mobiltyp i testdatan | iOS (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT005 Myndighetsportal för flygplatstillstånd, EXT009 Hotinformation och CERT-portal, EXT013 Utbildningsportal flygplatssäkerhet |
| SaaS-tjänster | VendorVault (SAAS005) |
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

Zoner som rollen behöver nå: MGMT, MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (1). VPN-profil: – (1). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor
- Säkerhetsklassade utrymmen

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 2, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 2 (1); registerkontroll: Genomförd (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P002 | Gustav Zielinski | gustav.zielinski@swedin.flyg |

