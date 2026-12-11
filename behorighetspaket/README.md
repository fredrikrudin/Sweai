# Behörighetspaket – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

En nyanställd beställer **paket** i Omada i stället för enskilda behörigheter. Ett paket samlar behörigheter i flera system och attesteras i ett steg. Paketen bygger på systemregistret (SYS) och flygsystemen (FLY), och alla är påhittade.

Varje nyanställd på IT får fyra slags paket:

1. **Grundpaket:** Tilldelas automatiskt vid anställning.
2. **Rollpaket:** Ett per grupp, med standardbehörigheterna för rollen.
3. **Flygplatspaket:** Ett per flygplats, med passerkort, körtillstånd och lokal flyginformation.
4. **Tilläggspaket:** Beställs vid behov, till exempel adminkonto, jour, distansarbete (VPN), flygsidan eller chef.

Attesten beror på innehållet:

- **Bara chef:** Paketet innehåller vanliga behörigheter.
- **Chef och systemägare:** Paketet innehåller administratörsroller.
- **Chef, systemägare och säkerhetschef:** Paketet innehåller system med säkerhetsskydd eller kräver säkerhetsprövning.

Paket med administratörsroller eller säkerhetsprövning omprövas var sjätte månad, övriga var tolfte.

Filerna finns också som CSV: `Behorighetspaket.csv`, `Paketinnehall.csv` och `Roll_till_paket.csv`. Länkarna går till den fiktiva Omada-portalen på `swedin.flyg`.

## Alla paket

| Paket-ID | Paket | Typ | Målgrupp | Antal | Attest | Säkerhetsprövning | Ledtid | Omprövning | Beställ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Alla i IT | 12 | Ingen (automatiskt) | Nej | 1 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-GRUND-IT) |
| PKG-R-SD | Rollpaket Servicedesk (1st line) | Rollpaket | Servicedesk (1st line) | 8 | Chef och systemägare | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-SD) |
| PKG-R-KLI | Rollpaket Klient och arbetsplats | Rollpaket | Klient och arbetsplats | 5 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-KLI) |
| PKG-R-TERM | Rollpaket Teknisk support i terminal | Rollpaket | Teknisk support i terminal | 10 | Chef och systemägare | Nej | 7 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-TERM) |
| PKG-R-MOB | Rollpaket Mobila enheter | Rollpaket | Mobila enheter | 3 | Chef och systemägare | Nej | 3 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-MOB) |
| PKG-R-NAT | Rollpaket Nätverk och kommunikation | Rollpaket | Nätverk och kommunikation | 9 | Chef, systemägare och säkerhetschef | Ja | 20 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-NAT) |
| PKG-R-SRV | Rollpaket Server, lagring och moln | Rollpaket | Server, lagring och moln | 6 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-SRV) |
| PKG-R-IAM | Rollpaket Identitet och behörighet | Rollpaket | Identitet och behörighet | 4 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-IAM) |
| PKG-R-DC | Rollpaket Driftcentral 24/7 | Rollpaket | Driftcentral 24/7 | 11 | Chef, systemägare och säkerhetschef | Ja | 15 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-DC) |
| PKG-R-FIS | Rollpaket Flyginformation och skyltning | Rollpaket | Flyginformation och skyltning | 10 | Chef, systemägare och säkerhetschef | Ja | 15 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-FIS) |
| PKG-R-GATE | Rollpaket Incheckning och gate | Rollpaket | Incheckning och gate | 8 | Chef, systemägare och säkerhetschef | Ja | 15 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-GATE) |
| PKG-R-BAG | Rollpaket Bagagesystem | Rollpaket | Bagagesystem | 6 | Chef, systemägare och säkerhetschef | Ja | 20 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-BAG) |
| PKG-R-PASS | Rollpaket Passer- och säkerhetssystem | Rollpaket | Passer- och säkerhetssystem | 9 | Chef, systemägare och säkerhetschef | Ja | 20 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-PASS) |
| PKG-R-EKHR | Rollpaket Ekonomi- och HR-system | Rollpaket | Ekonomi- och HR-system | 7 | Chef och systemägare | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-EKHR) |
| PKG-R-INT | Rollpaket Integration | Rollpaket | Integration | 8 | Chef, systemägare och säkerhetschef | Ja | 15 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-INT) |
| PKG-R-DEV | Rollpaket Utveckling | Rollpaket | Utveckling | 5 | Chef | Nej | 3 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-DEV) |
| PKG-R-DATA | Rollpaket Data, analys och AI | Rollpaket | Data, analys och AI | 9 | Chef, systemägare och säkerhetschef | Ja | 15 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-DATA) |
| PKG-R-INC | Rollpaket Incident och problem | Rollpaket | Incident och problem | 3 | Chef | Nej | 2 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-INC) |
| PKG-R-CHG | Rollpaket Ändring och CAB | Rollpaket | Ändring och CAB | 3 | Chef | Nej | 2 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-CHG) |
| PKG-R-REL | Rollpaket Release | Rollpaket | Release | 3 | Chef | Nej | 1 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-REL) |
| PKG-R-CMDB | Rollpaket CMDB och konfiguration | Rollpaket | CMDB och konfiguration | 3 | Chef och systemägare | Nej | 2 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-CMDB) |
| PKG-R-SEC | Rollpaket IT-säkerhet | Rollpaket | IT-säkerhet | 8 | Chef, systemägare och säkerhetschef | Ja | 20 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-SEC) |
| PKG-R-ARK | Rollpaket Arkitektur | Rollpaket | Arkitektur | 4 | Chef | Nej | 3 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-ARK) |
| PKG-R-GOV | Rollpaket Styrning och leverantörer | Rollpaket | Styrning och leverantörer | 4 | Chef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-GOV) |
| PKG-R-DPO | Rollpaket Dataskydd | Rollpaket | Dataskydd | 6 | Chef och systemägare | Nej | 3 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-DPO) |
| PKG-R-CYB | Rollpaket Cybersäkerhet | Rollpaket | Cybersäkerhet | 10 | Chef, systemägare och säkerhetschef | Ja | 20 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-R-CYB) |
| PKG-P-EDS | Flygplatspaket Edsbyn | Flygplatspaket | Alla som arbetar på plats | 4 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-P-EDS) |
| PKG-P-ORE | Flygplatspaket Öregrund | Flygplatspaket | Alla som arbetar på plats | 4 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-P-ORE) |
| PKG-P-BOH | Flygplatspaket Bohus | Flygplatspaket | Alla som arbetar på plats | 4 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-P-BOH) |
| PKG-T-ADMIN | Tillägg adminkonto | Tilläggspaket | Tekniker med administratörsroll | 1 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-ADMIN) |
| PKG-T-JOUR | Tillägg jour och beredskap | Tilläggspaket | Alla som går jour | 4 | Chef, systemägare och säkerhetschef | Ja | 15 | 6 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-JOUR) |
| PKG-T-FLYGSIDA | Tillägg flygsidan | Tilläggspaket | Tekniker som arbetar på flygsidan | 3 | Chef, systemägare och säkerhetschef | Ja | 20 | 6 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-FLYGSIDA) |
| PKG-T-CAB | Tillägg CAB-medlem | Tilläggspaket | Utsedda CAB-representanter | 2 | Chef | Nej | 2 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-CAB) |
| PKG-T-AI | Tillägg AI och Copilot | Tilläggspaket | Medarbetare som arbetar med AI | 2 | Chef | Nej | 3 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-AI) |
| PKG-T-CHEF | Tillägg chef | Tilläggspaket | Grupp- och enhetschefer | 4 | Chef | Nej | 2 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-CHEF) |
| PKG-T-VPN | Tillägg distansarbete (VPN) | Tilläggspaket | Medarbetare som arbetar hemifrån | 1 | Chef | Nej | 1 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-VPN) |
| PKG-T-VPN-ADMIN | Tillägg distansarbete för administratörer (VPN) | Tilläggspaket | Administratörer som arbetar hemifrån | 2 | Chef, systemägare och säkerhetschef | Nej | 5 | 12 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-VPN-ADMIN) |
| PKG-T-KRIS | Tillägg krisledning | Tilläggspaket | Utsedda i krisledningsgruppen | 2 | Chef, systemägare och säkerhetschef | Ja | 20 | 6 månader | [Beställ](https://omada.swedin.flyg/paket/PKG-T-KRIS) |

## Vilka paket varje roll får

| Roll (grupp) | Grundpaket | Rollpaket | Flygplatspaket | Tilläggspaket |
| --- | --- | --- | --- | --- |
| Servicedesk (1st line) | PKG-GRUND-IT | PKG-R-SD | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-JOUR |
| Klient och arbetsplats | PKG-GRUND-IT | PKG-R-KLI | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-ADMIN |
| Teknisk support i terminal | PKG-GRUND-IT | PKG-R-TERM | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-FLYGSIDA |
| Mobila enheter | PKG-GRUND-IT | PKG-R-MOB | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| Nätverk och kommunikation | PKG-GRUND-IT | PKG-R-NAT | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-ADMIN, PKG-T-JOUR, PKG-T-FLYGSIDA |
| Server, lagring och moln | PKG-GRUND-IT | PKG-R-SRV | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-ADMIN, PKG-T-JOUR |
| Identitet och behörighet | PKG-GRUND-IT | PKG-R-IAM | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-ADMIN |
| Driftcentral 24/7 | PKG-GRUND-IT | PKG-R-DC | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-JOUR |
| Flyginformation och skyltning | PKG-GRUND-IT | PKG-R-FIS | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-JOUR |
| Incheckning och gate | PKG-GRUND-IT | PKG-R-GATE | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-FLYGSIDA |
| Bagagesystem | PKG-GRUND-IT | PKG-R-BAG | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-JOUR, PKG-T-FLYGSIDA |
| Passer- och säkerhetssystem | PKG-GRUND-IT | PKG-R-PASS | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-ADMIN, PKG-T-FLYGSIDA |
| Ekonomi- och HR-system | PKG-GRUND-IT | PKG-R-EKHR | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| Integration | PKG-GRUND-IT | PKG-R-INT | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| Utveckling | PKG-GRUND-IT | PKG-R-DEV | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| Data, analys och AI | PKG-GRUND-IT | PKG-R-DATA | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-AI |
| Incident och problem | PKG-GRUND-IT | PKG-R-INC | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| Ändring och CAB | PKG-GRUND-IT | PKG-R-CHG | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-CAB |
| Release | PKG-GRUND-IT | PKG-R-REL | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-CAB |
| CMDB och konfiguration | PKG-GRUND-IT | PKG-R-CMDB | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| IT-säkerhet | PKG-GRUND-IT | PKG-R-SEC | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-KRIS |
| Arkitektur | PKG-GRUND-IT | PKG-R-ARK | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| Styrning och leverantörer | PKG-GRUND-IT | PKG-R-GOV | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | – |
| Cybersäkerhet | PKG-GRUND-IT | PKG-R-CYB | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-ADMIN, PKG-T-FLYGSIDA, PKG-T-KRIS |
| Dataskydd | PKG-GRUND-IT | PKG-R-DPO | PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH efter placering | PKG-T-KRIS |
| Alla chefer | PKG-GRUND-IT | Gruppens rollpaket | Efter placering | PKG-T-CHEF |

## Innehåll per paket

### PKG-GRUND-IT – Grundpaket IT

Tilldelas automatiskt vid anställning: e-post, Teams, intranät, ärendehantering, HR och avvikelserapportering. Attest: Ingen (automatiskt).

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS001 | E-post och kalender | Användare | 0 | Nej |
| SYS002 | Teams | Användare | 0 | Nej |
| SYS003 | Intranät | Läsare | 0 | Nej |
| SYS004 | Fillagring | Användare | 0 | Nej |
| SYS007 | Katalogtjänst och identitet | Användare | 0 | Nej |
| SYS044 | HR-system | Medarbetare | 0 | Nej |
| SYS045 | Tidrapportering | Medarbetare | 0 | Nej |
| SYS015 | Ärendehantering ITSM | Agent (ITIL) | 0 | Nej |
| SYS005 | Dokumentation och wiki | Läsare | 1 | Nej |
| SYS009 | Behörighetshantering (IGA) | Beställare | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Rapportör | 0 | Nej |
| FLY028 | Personalplanering markservice | Medarbetare | 0 | Nej |

### PKG-R-SD – Rollpaket Servicedesk (1st line)

Standardbehörigheter för en ny medarbetare i Servicedesk (1st line). Attest: Chef och systemägare.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS014 | Fjärrsupport | Supporttekniker | 2 | Nej |
| SYS011 | Klienthantering | Helpdeskoperatör | 3 | Nej |
| SYS007 | Katalogtjänst och identitet | Helpdeskadministratör | 3 | Nej |
| SYS008 | Active Directory | Kontooperatör | 3 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | 2 | Nej |
| FLY013 | Boardingkortsläsare vid gate (BGR) | Supporttekniker | 5 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Utropare | 3 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Rapportör | 0 | Nej |

### PKG-R-KLI – Rollpaket Klient och arbetsplats

Standardbehörigheter för en ny medarbetare i Klient och arbetsplats. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS011 | Klienthantering | Intune-administratör | 3 | Nej |
| SYS012 | Klienthantering on-prem | Fullständig administratör | 3 | Nej |
| SYS031 | Skydd för klienter och servrar | Läsbehörighet | 3 | Nej |
| SYS014 | Fjärrsupport | Supporttekniker | 2 | Nej |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | 5 | Nej |

### PKG-R-TERM – Rollpaket Teknisk support i terminal

Standardbehörigheter för en ny medarbetare i Teknisk support i terminal. Attest: Chef och systemägare.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS014 | Fjärrsupport | Supporttekniker | 2 | Nej |
| SYS054 | Gemensamma incheckningsdiskar (CUPPS) | Supporttekniker | 7 | Nej |
| SYS055 | Självincheckning och bagagelämning | Supporttekniker | 7 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | 5 | Nej |
| SYS011 | Klienthantering | Helpdeskoperatör | 3 | Nej |
| FLY013 | Boardingkortsläsare vid gate (BGR) | Supporttekniker | 5 | Nej |
| FLY003 | Dockningssystem för flygplan (VDGS) | Läsbehörighet | 7 | Nej |
| FLY004 | Styrsystem passagerarbryggor | Underhållstekniker | 7 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Systemadministratör | 3 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |

### PKG-R-MOB – Rollpaket Mobila enheter

Standardbehörigheter för en ny medarbetare i Mobila enheter. Attest: Chef och systemägare.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS013 | Mobilhantering iOS | Administratör | 3 | Nej |
| SYS011 | Klienthantering | Intune-administratör | 3 | Nej |
| SYS014 | Fjärrsupport | Supporttekniker | 2 | Nej |

### PKG-R-NAT – Rollpaket Nätverk och kommunikation

Standardbehörigheter för en ny medarbetare i Nätverk och kommunikation. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS023 | Nätverkshantering | Nätverksadministratör | 5 | Nej |
| SYS024 | Nätverksåtkomstkontroll | Policyadministratör | 5 | Nej |
| SYS025 | Brandväggshantering | Regeladministratör | 7 | Nej |
| SYS026 | Trådlöst nätverk | Administratör | 3 | Nej |
| SYS022 | Nätverksövervakning | Administratör | 3 | Nej |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | 5 | Nej |
| FLY008 | Fordonsspårning flygsidan | Administratör | 15 | Ja |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Systemadministratör | 20 | Ja |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |

### PKG-R-SRV – Rollpaket Server, lagring och moln

Standardbehörigheter för en ny medarbetare i Server, lagring och moln. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS027 | Virtualisering | Administratör | 3 | Nej |
| SYS028 | Molnplattform | Contributor | 3 | Nej |
| SYS029 | Säkerhetskopiering | Backupadministratör | 3 | Nej |
| SYS030 | Lagring | Lagringsadministratör | 3 | Nej |
| SYS020 | Applikationsövervakning | Operatör | 2 | Nej |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | 5 | Nej |

### PKG-R-IAM – Rollpaket Identitet och behörighet

Standardbehörigheter för en ny medarbetare i Identitet och behörighet. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS007 | Katalogtjänst och identitet | Global administratör | 5 | Nej |
| SYS008 | Active Directory | Domänadministratör | 5 | Nej |
| SYS009 | Behörighetshantering (IGA) | Behörighetsadministratör | 3 | Nej |
| SYS010 | Privilegierade konton (PAM) | PAM-administratör | 5 | Nej |

### PKG-R-DC – Rollpaket Driftcentral 24/7

Standardbehörigheter för en ny medarbetare i Driftcentral 24/7. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS019 | Händelse- och larmhantering | Operatör | 2 | Nej |
| SYS020 | Applikationsövervakning | Operatör | 2 | Nej |
| SYS021 | Loggplattform | Sökanvändare | 3 | Nej |
| SYS022 | Nätverksövervakning | Operatör | 3 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | 2 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | 5 | Nej |
| FLY020 | Flygplatsens ledningscentral (APOC) | Driftledare | 15 | Ja |
| FLY001 | Banförhållanderapportering (RCR) | Läsbehörighet | 5 | Nej |
| FLY018 | NOTAM och flyginformationstjänst (AIS) | Läsbehörighet | 5 | Nej |
| FLY019 | Väderinformation (METAR/TAF) | Läsbehörighet | 1 | Nej |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Larmoperatör | 15 | Ja |

### PKG-R-FIS – Rollpaket Flyginformation och skyltning

Standardbehörigheter för en ny medarbetare i Flyginformation och skyltning. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS050 | Flygplatsdatabas (AODB) | Systemadministratör | 15 | Ja |
| SYS051 | Flyginformationsskyltning (FIDS) | Systemadministratör | 5 | Nej |
| SYS052 | Resursplanering gate och uppställningsplats | Systemadministratör | 5 | Nej |
| SYS053 | Samordnad beslutsdata (A-CDM) | Systemadministratör | 15 | Ja |
| SYS038 | Integrationsplattform | Läsbehörighet | 3 | Nej |
| FLY017 | Slotkoordinering | Administratör | 5 | Nej |
| FLY018 | NOTAM och flyginformationstjänst (AIS) | Administratör | 5 | Nej |
| FLY005 | Turnaroundplanering | Administratör | 3 | Nej |
| FLY001 | Banförhållanderapportering (RCR) | Systemadministratör | 5 | Nej |
| FLY019 | Väderinformation (METAR/TAF) | Administratör | 1 | Nej |

### PKG-R-GATE – Rollpaket Incheckning och gate

Standardbehörigheter för en ny medarbetare i Incheckning och gate. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS054 | Gemensamma incheckningsdiskar (CUPPS) | Plattformsadministratör | 7 | Nej |
| SYS055 | Självincheckning och bagagelämning | Administratör | 7 | Nej |
| SYS050 | Flygplatsdatabas (AODB) | Läsbehörighet | 15 | Ja |
| SYS056 | Bagageavstämning (BRS) | Läsbehörighet | 15 | Ja |
| FLY013 | Boardingkortsläsare vid gate (BGR) | Administratör | 5 | Nej |
| FLY003 | Dockningssystem för flygplan (VDGS) | Systemadministratör | 7 | Nej |
| FLY004 | Styrsystem passagerarbryggor | Systemadministratör | 7 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |

### PKG-R-BAG – Rollpaket Bagagesystem

Standardbehörigheter för en ny medarbetare i Bagagesystem. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS057 | Styrsystem bagagehantering | Underhållstekniker | 20 | Ja |
| SYS056 | Bagageavstämning (BRS) | Systemadministratör | 15 | Ja |
| SYS050 | Flygplatsdatabas (AODB) | Läsbehörighet | 15 | Ja |
| SYS020 | Applikationsövervakning | Läsbehörighet | 2 | Nej |
| FLY015 | Hittegods och försenat bagage | Administratör | 2 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |

### PKG-R-PASS – Rollpaket Passer- och säkerhetssystem

Standardbehörigheter för en ny medarbetare i Passer- och säkerhetssystem. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS058 | Passersystem | Systemadministratör | 20 | Ja |
| SYS059 | Videoövervakning | Systemadministratör | 20 | Ja |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | 5 | Nej |
| SYS024 | Nätverksåtkomstkontroll | Helpdesk | 5 | Nej |
| FLY010 | Kortproduktion och ID-kort | Systemadministratör | 20 | Ja |
| FLY011 | Säkerhetskontroll, skannerhantering | Systemadministratör | 20 | Ja |
| FLY002 | Flygfältsbelysning (AGL) | Systemadministratör | 20 | Ja |
| FLY009 | Körtillstånd flygsidan | Administratör | 2 | Nej |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Systemadministratör | 15 | Ja |

### PKG-R-EKHR – Rollpaket Ekonomi- och HR-system

Standardbehörigheter för en ny medarbetare i Ekonomi- och HR-system. Attest: Chef och systemägare.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS043 | Affärssystem | Basis-administratör | 5 | Nej |
| SYS044 | HR-system | HR-administratör | 5 | Nej |
| SYS045 | Tidrapportering | Administratör | 3 | Nej |
| SYS046 | E-handel och inköp | Administratör | 2 | Nej |
| FLY027 | Flygplatsavgifter och debitering | Administratör | 5 | Nej |
| FLY028 | Personalplanering markservice | Administratör | 3 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Administratör | 3 | Nej |

### PKG-R-INT – Rollpaket Integration

Standardbehörigheter för en ny medarbetare i Integration. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS038 | Integrationsplattform | Utvecklare | 3 | Nej |
| SYS039 | Molnintegration | Logic App Contributor | 3 | Nej |
| SYS028 | Molnplattform | Reader | 3 | Nej |
| SYS036 | Kodlagring | Utvecklare | 1 | Nej |
| SYS035 | Utvecklingsplattform | Basic | 1 | Nej |
| FLY007 | Bränsledepå och tankning | Administratör | 5 | Nej |
| FLY016 | Frakt och cargo | Administratör | 15 | Ja |
| FLY029 | Parkering och taxi | Administratör | 2 | Nej |

### PKG-R-DEV – Rollpaket Utveckling

Standardbehörigheter för en ny medarbetare i Utveckling. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS035 | Utvecklingsplattform | Basic | 1 | Nej |
| SYS036 | Kodlagring | Utvecklare | 1 | Nej |
| SYS037 | Kodkvalitet | Användare | 1 | Nej |
| SYS028 | Molnplattform | Contributor | 3 | Nej |
| SYS018 | Releasehantering | Läsbehörighet | 1 | Nej |

### PKG-R-DATA – Rollpaket Data, analys och AI

Standardbehörigheter för en ny medarbetare i Data, analys och AI. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS040 | Rapportering och analys | Arbetsyteadministratör | 1 | Nej |
| SYS041 | Dataplattform | Dataingenjör | 3 | Nej |
| SYS042 | AI-utvecklingsplattform | Utvecklare | 3 | Nej |
| SYS006 | AI-assistent | Licensierad användare | 2 | Nej |
| SYS036 | Kodlagring | Utvecklare | 1 | Nej |
| FLY030 | Flygplatsstatistik och rapportering | Administratör | 1 | Nej |
| FLY012 | Kömätning och passagerarflöde | Administratör | 2 | Nej |
| FLY020 | Flygplatsens ledningscentral (APOC) | Administratör | 15 | Ja |
| FLY026 | Bullermätning och miljöövervakning | Administratör | 2 | Nej |

### PKG-R-INC – Rollpaket Incident och problem

Standardbehörigheter för en ny medarbetare i Incident och problem. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS015 | Ärendehantering ITSM | Processägare | 1 | Nej |
| SYS019 | Händelse- och larmhantering | Läsbehörighet | 2 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | 2 | Nej |

### PKG-R-CHG – Rollpaket Ändring och CAB

Standardbehörigheter för en ny medarbetare i Ändring och CAB. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS017 | Ändringshantering | Change manager | 1 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | 2 | Nej |
| SYS018 | Releasehantering | Läsbehörighet | 1 | Nej |

### PKG-R-REL – Rollpaket Release

Standardbehörigheter för en ny medarbetare i Release. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS018 | Releasehantering | Releaseansvarig | 1 | Nej |
| SYS017 | Ändringshantering | Implementatör | 1 | Nej |
| SYS035 | Utvecklingsplattform | Intressent | 1 | Nej |

### PKG-R-CMDB – Rollpaket CMDB och konfiguration

Standardbehörigheter för en ny medarbetare i CMDB och konfiguration. Attest: Chef och systemägare.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS016 | Konfigurationsdatabas | CMDB-administratör | 2 | Nej |
| SYS047 | Arkitekturregister | Läsare | 1 | Nej |
| SYS048 | Licenshantering | Läsbehörighet | 2 | Nej |

### PKG-R-SEC – Rollpaket IT-säkerhet

Standardbehörigheter för en ny medarbetare i IT-säkerhet. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS032 | Säkerhetsövervakning (SIEM) | Responder | 7 | Nej |
| SYS031 | Skydd för klienter och servrar | Säkerhetsadministratör | 3 | Nej |
| SYS033 | Sårbarhetsskanning | Skanningsoperatör | 5 | Nej |
| SYS034 | Informationsskydd | Granskare | 3 | Nej |
| SYS021 | Loggplattform | Power user | 3 | Nej |
| FLY023 | Krisledning och beredskap | Administratör | 15 | Ja |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Användare | 20 | Ja |
| FLY011 | Säkerhetskontroll, skannerhantering | Övervakning | 20 | Ja |

### PKG-R-ARK – Rollpaket Arkitektur

Standardbehörigheter för en ny medarbetare i Arkitektur. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS047 | Arkitekturregister | Redaktör | 1 | Nej |
| SYS005 | Dokumentation och wiki | Redaktör | 1 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | 2 | Nej |
| SYS028 | Molnplattform | Reader | 3 | Nej |

### PKG-R-GOV – Rollpaket Styrning och leverantörer

Standardbehörigheter för en ny medarbetare i Styrning och leverantörer. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS048 | Licenshantering | Licensanalytiker | 2 | Nej |
| SYS049 | Upphandling och avtal | Handläggare | 2 | Nej |
| SYS046 | E-handel och inköp | Attestant | 2 | Nej |
| SYS043 | Affärssystem | Attestant | 5 | Nej |

### PKG-R-DPO – Rollpaket Dataskydd

Läsbehörighet för granskning av personuppgiftsbehandling, avtal, loggar och personuppgiftsincidenter. Attest: Chef och systemägare.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS034 | Informationsskydd | Granskare | 3 | Nej |
| SYS049 | Upphandling och avtal | Läsbehörighet | 2 | Nej |
| SYS047 | Arkitekturregister | Läsare | 1 | Nej |
| SYS021 | Loggplattform | Sökanvändare | 3 | Nej |
| SYS040 | Rapportering och analys | Läsare | 1 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Utredare | 0 | Nej |

### PKG-R-CYB – Rollpaket Cybersäkerhet

Behörigheter för penetrationstester, sårbarhetsskanning, OT-säkerhet och incidentstöd. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS032 | Säkerhetsövervakning (SIEM) | Responder | 7 | Ja |
| SYS033 | Sårbarhetsskanning | Administratör | 5 | Ja |
| SYS031 | Skydd för klienter och servrar | Säkerhetsoperatör | 3 | Nej |
| SYS021 | Loggplattform | Power user | 3 | Nej |
| SYS025 | Brandväggshantering | Läsbehörighet | 7 | Ja |
| SYS024 | Nätverksåtkomstkontroll | Helpdesk | 5 | Ja |
| SYS022 | Nätverksövervakning | Läsbehörighet | 3 | Nej |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | 5 | Ja |
| FLY011 | Säkerhetskontroll, skannerhantering | Övervakning | 20 | Ja |
| FLY023 | Krisledning och beredskap | Läsbehörighet | 15 | Ja |

### PKG-P-EDS – Flygplatspaket Edsbyn

Passerkort och tillträde till huvudkontoret och driftcentralen, ansökan om körtillstånd och lokal flyginformation. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS058 | Passersystem | Tillträde zon kontor och terminal Edsbyn | 5 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Utropare | 3 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | 5 | Nej |

### PKG-P-ORE – Flygplatspaket Öregrund

Passerkort och tillträde till terminalen och flygsidan i Öregrund, ansökan om körtillstånd och lokal flyginformation. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS058 | Passersystem | Tillträde zon kontor och terminal Öregrund | 5 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Utropare | 3 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | 5 | Nej |

### PKG-P-BOH – Flygplatspaket Bohus

Passerkort och tillträde till terminalen och flygsidan i Bohus, ansökan om körtillstånd och lokal flyginformation. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS058 | Passersystem | Tillträde zon kontor och terminal Bohus | 5 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Utropare | 3 | Nej |
| SYS051 | Flyginformationsskyltning (FIDS) | Läsbehörighet | 5 | Nej |

### PKG-T-ADMIN – Tillägg adminkonto

Separat adminkonto via PAM, krävs för alla administratörsroller. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | 5 | Nej |

### PKG-T-JOUR – Tillägg jour och beredskap

Läsbehörighet i övervakning och larm för jourpass, inklusive nattpass i Edsbyn. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS019 | Händelse- och larmhantering | Läsbehörighet | 2 | Nej |
| SYS020 | Applikationsövervakning | Läsbehörighet | 2 | Nej |
| FLY020 | Flygplatsens ledningscentral (APOC) | Läsbehörighet | 15 | Ja |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Larmoperatör | 15 | Ja |

### PKG-T-FLYGSIDA – Tillägg flygsidan

Tillträde till flygsidan, körtillstånd och fordonsspårning; kräver säkerhetsprövning. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS058 | Passersystem | Tillträde zon flygsida | 20 | Ja |
| FLY009 | Körtillstånd flygsidan | Sökande | 2 | Nej |
| FLY008 | Fordonsspårning flygsidan | Trafikledare flygsida | 15 | Ja |

### PKG-T-CAB – Tillägg CAB-medlem

Rätt att granska och godkänna ändringar i CAB. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS017 | Ändringshantering | CAB-medlem | 1 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | 2 | Nej |

### PKG-T-AI – Tillägg AI och Copilot

Copilot-licens och tillgång till AI-utvecklingsplattformen. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS006 | AI-assistent | Licensierad användare | 2 | Nej |
| SYS042 | AI-utvecklingsplattform | Utvecklare | 3 | Nej |

### PKG-T-CHEF – Tillägg chef

Attesträtt för behörigheter, tid, inköp och HR. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| SYS009 | Behörighetshantering (IGA) | Attestant | 0 | Nej |
| SYS044 | HR-system | Chef | 0 | Nej |
| SYS045 | Tidrapportering | Attestant | 0 | Nej |
| SYS046 | E-handel och inköp | Attestant | 2 | Nej |

### PKG-T-VPN – Tillägg distansarbete (VPN)

VPN-profil Kontor för interna system hemifrån; klienten installeras automatiskt via Intune. Attest: Chef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| INF-VPN | Fjärråtkomst (VPN, SweDin Connect) | Profil Kontor | 1 | Nej |

### PKG-T-VPN-ADMIN – Tillägg distansarbete för administratörer (VPN)

VPN-profil Admin med FIDO2-nyckel och hopp via PAM; kräver PKG-T-VPN och PKG-T-ADMIN. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| INF-VPN | Fjärråtkomst (VPN, SweDin Connect) | Profil Admin | 3 | Nej |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | 5 | Nej |

### PKG-T-KRIS – Tillägg krisledning

Krisledningsverktyg och radio; kräver säkerhetsprövning. Attest: Chef, systemägare och säkerhetschef.

| System-ID | System | Behörighetsroll | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- |
| FLY023 | Krisledning och beredskap | Krisledningsgrupp | 15 | Ja |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Användare | 20 | Ja |

## Kolumner per fil

### `Behorighetspaket.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Paket-ID | Behörighetspaketets ID, till exempel PKG-R-SD |
| Paket | Paketets namn |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Målgrupp | Vilka paketet är avsett för |
| Flygplats | Flygplats som paketet gäller (Alla, Edsbyn, Öregrund eller Bohus) |
| Beskrivning | Kort beskrivning |
| Antal behörigheter | Antal behörigheter i paketet |
| Attest | Vem som ska attestera |
| Säkerhetsprövning | Om säkerhetsprövning krävs (Ja/Nej) |
| Längsta ledtid (dagar) | Längsta ledtiden bland behörigheterna, i arbetsdagar |
| Omprövning | Hur ofta behörigheten omprövas |
| Beställningslänk | Fiktiv länk till beställning i Omada |

### `Paketinnehall.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Paket-ID | Behörighetspaketets ID, till exempel PKG-R-SD |
| Paket | Paketets namn |
| System-ID | Systemets ID (SYS, FLY, EXT eller SAAS) |
| System | Systemets namn |
| Behörighetsroll | Rollen i systemet |
| Ledtid (dagar) | Ledtid i arbetsdagar från beställning till behörighet |
| Säkerhetsprövning | Om säkerhetsprövning krävs (Ja/Nej) |

### `Roll_till_paket.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Roll (grupp) | IT-grupp som rollen gäller |
| Grundpaket | Grundpaket som alla får |
| Rollpaket | Gruppens rollpaket |
| Flygplatspaket | Paket för placeringen |
| Tilläggspaket | Paket som beställs vid behov |

