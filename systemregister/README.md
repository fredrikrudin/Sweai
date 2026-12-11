# Systemregister – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

59 påhittade IT-system med ägande grupp, systemförvaltare, zon, klassning enligt LIS, behörighetsroller, beställningsväg och ledtid. Produktnamnen är exempel på typiska verktyg; NAC-systemet är det fiktiva PortWarden. Fler system finns i [flygsystem](../flygsystem/Flygsystem.md) (30), [externa appar](../externa_appar/README.md) (15) och [SaaS](../saas/README.md) (5). Detaljerad dokumentation av fem system finns i `03_Systemdokumentation.docx`.

- `Systemregister.csv`: alla 59 system.
- `Behorighet_per_roll.csv`: vilka system och behörigheter varje IT-grupp behöver.

## System

| ID | System | Produkt | Zon | Ägande grupp | Systemförvaltare | KRT |
| --- | --- | --- | --- | --- | --- | --- |
| SYS001 | E-post och kalender | Microsoft Exchange Online | MOLN | Klient och arbetsplats | Nazanin Karimi | K2-R1-T2 |
| SYS002 | Teams | Microsoft Teams | MOLN | Klient och arbetsplats | Dragan Petrović | K2-R1-T2 |
| SYS003 | Intranät | Microsoft SharePoint Online | MOLN | Integration | Camilla Engström | K1-R1-T1 |
| SYS004 | Fillagring | Microsoft OneDrive | MOLN | Klient och arbetsplats | Nazanin Karimi | K2-R1-T1 |
| SYS005 | Dokumentation och wiki | Atlassian Confluence | SERVER | Arkitektur | Yousef Darwish | K2-R2-T1 |
| SYS006 | AI-assistent | Microsoft 365 Copilot | MOLN | Data, analys och AI | Ida Norberg | K2-R1-T1 |
| SYS007 | Katalogtjänst och identitet | Microsoft Entra ID | MOLN | Identitet och behörighet | Anders Nyström | K3-R3-T3 |
| SYS008 | Active Directory | Microsoft Active Directory | SERVER | Identitet och behörighet | Anders Nyström | K3-R3-T3 |
| SYS009 | Behörighetshantering (IGA) | Omada Identity | SERVER | Identitet och behörighet | Daniel Engström | K2-R3-T2 |
| SYS010 | Privilegierade konton (PAM) | CyberArk Privileged Access | MGMT | Identitet och behörighet | Anders Nyström | K3-R3-T2 |
| SYS011 | Klienthantering | Microsoft Intune | MOLN | Klient och arbetsplats | Frida Hedlund | K2-R3-T2 |
| SYS012 | Klienthantering on-prem | Microsoft Configuration Manager | SERVER | Klient och arbetsplats | Nazanin Karimi | K2-R2-T1 |
| SYS013 | Mobilhantering iOS | Jamf Pro | MOLN | Mobila enheter | Selam Tesfaye | K2-R2-T1 |
| SYS014 | Fjärrsupport | BeyondTrust Remote Support | DMZ | Servicedesk (1st line) | Helena Westerlund | K2-R2-T2 |
| SYS015 | Ärendehantering ITSM | ServiceNow ITSM | MOLN | Incident och problem | Pim Tran | K2-R2-T3 |
| SYS016 | Konfigurationsdatabas | ServiceNow CMDB | MOLN | CMDB och konfiguration | Johanna Engström | K2-R3-T2 |
| SYS017 | Ändringshantering | ServiceNow Change Management | MOLN | Ändring och CAB | Emma Ekström | K1-R3-T2 |
| SYS018 | Releasehantering | ServiceNow Release Management | MOLN | Release | Jun Wang | K1-R2-T1 |
| SYS019 | Händelse- och larmhantering | ServiceNow Event Management | MOLN | Driftcentral 24/7 | Rebwar Rashid | K2-R2-T3 |
| SYS020 | Applikationsövervakning | Dynatrace | SERVER | Driftcentral 24/7 | Lin Zhang | K2-R2-T3 |
| SYS021 | Loggplattform | Splunk Enterprise | SERVER | Driftcentral 24/7 | Rebwar Rashid | K3-R3-T2 |
| SYS022 | Nätverksövervakning | SolarWinds NPM | MGMT | Nätverk och kommunikation | Karl Lindqvist | K2-R2-T3 |
| SYS023 | Nätverkshantering | Cisco Catalyst Center | MGMT | Nätverk och kommunikation | Sofia Lindqvist | K3-R3-T3 |
| SYS024 | Nätverksåtkomstkontroll | PortWarden NAC (fiktiv) | MGMT | Nätverk och kommunikation | Sahra Warsame | K3-R3-T3 |
| SYS025 | Brandväggshantering | Palo Alto Networks Panorama | MGMT | Nätverk och kommunikation | Ananya Patel | K3-R3-T3 |
| SYS026 | Trådlöst nätverk | HPE Aruba Networking Central | MGMT | Nätverk och kommunikation | Sofia Lindqvist | K2-R2-T3 |
| SYS027 | Virtualisering | VMware vSphere | MGMT | Server, lagring och moln | Viktor Hellberg | K2-R3-T3 |
| SYS028 | Molnplattform | Microsoft Azure | MOLN | Server, lagring och moln | Gustav Lundgren | K2-R3-T2 |
| SYS029 | Säkerhetskopiering | Veeam Backup & Replication | MGMT | Server, lagring och moln | Gustav Lundgren | K3-R3-T2 |
| SYS030 | Lagring | NetApp ONTAP | MGMT | Server, lagring och moln | Agnieszka Zielinski | K2-R3-T3 |
| SYS031 | Skydd för klienter och servrar | Microsoft Defender for Endpoint | MOLN | IT-säkerhet | Therese Bergström | K2-R3-T2 |
| SYS032 | Säkerhetsövervakning (SIEM) | Microsoft Sentinel | MOLN | IT-säkerhet | Malin Lindahl | K3-R3-T2 |
| SYS033 | Sårbarhetsskanning | Tenable Vulnerability Management | MGMT | IT-säkerhet | Gustav Zielinski | K3-R2-T1 |
| SYS034 | Informationsskydd | Microsoft Purview | MOLN | IT-säkerhet | Matilda Ekström | K2-R2-T1 |
| SYS035 | Utvecklingsplattform | Azure DevOps | MOLN | Utveckling | Martin Lindqvist | K1-R2-T1 |
| SYS036 | Kodlagring | GitHub Enterprise | MOLN | Utveckling | Arash Tehrani | K2-R3-T1 |
| SYS037 | Kodkvalitet | SonarQube | SERVER | Utveckling | Niklas Falk | K1-R1-T1 |
| SYS038 | Integrationsplattform | MuleSoft Anypoint Platform | SERVER | Integration | Dilan Barzani | K2-R3-T3 |
| SYS039 | Molnintegration | Azure Logic Apps | MOLN | Integration | Dilan Barzani | K2-R2-T2 |
| SYS040 | Rapportering och analys | Microsoft Power BI | MOLN | Data, analys och AI | Sanjay Reddy | K2-R2-T1 |
| SYS041 | Dataplattform | Databricks | MOLN | Data, analys och AI | Karin Forsberg | K2-R2-T1 |
| SYS042 | AI-utvecklingsplattform | Azure AI Foundry | MOLN | Data, analys och AI | Dilan Rashid | K2-R2-T1 |
| SYS043 | Affärssystem | SAP S/4HANA | SERVER | Ekonomi- och HR-system | Gustav Sjöberg | K2-R3-T2 |
| SYS044 | HR-system | Workday HCM | MOLN | Ekonomi- och HR-system | Karl Holm | K2-R2-T1 |
| SYS045 | Tidrapportering | Flex HRM | MOLN | Ekonomi- och HR-system | Oskar Wiśniewski | K2-R2-T1 |
| SYS046 | E-handel och inköp | Visma Proceedo | MOLN | Ekonomi- och HR-system | Karl Holm | K1-R2-T1 |
| SYS047 | Arkitekturregister | SAP LeanIX | MOLN | Arkitektur | Yousef Darwish | K1-R2-T1 |
| SYS048 | Licenshantering | Flexera One | MOLN | Styrning och leverantörer | Ulrika Laaksonen | K1-R2-T1 |
| SYS049 | Upphandling och avtal | Visma TendSign | MOLN | Styrning och leverantörer | Baran Kaya | K2-R2-T1 |
| SYS050 | Flygplatsdatabas (AODB) | Amadeus Airport Operational Database | OP | Flyginformation och skyltning | Gustav Westerlund | K2-R3-T3 |
| SYS051 | Flyginformationsskyltning (FIDS) | Amadeus FIDS | OP | Flyginformation och skyltning | Gustav Westerlund | K0-R3-T3 |
| SYS052 | Resursplanering gate och uppställningsplats | Amadeus Airport Resource Management | OP | Flyginformation och skyltning | Daniel Dahl | K1-R3-T3 |
| SYS053 | Samordnad beslutsdata (A-CDM) | A-CDM-plattform | OP | Flyginformation och skyltning | Anna Hedlund | K2-R3-T3 |
| SYS054 | Gemensamma incheckningsdiskar (CUPPS) | SITA Flex | OP | Incheckning och gate | Mikael Engström | K2-R2-T3 |
| SYS055 | Självincheckning och bagagelämning | SITA Smart Path | OP | Incheckning och gate | Camilla Holm | K2-R2-T3 |
| SYS056 | Bagageavstämning (BRS) | SITA BagManager | OP | Bagagesystem | Mohamed Abdullahi | K2-R3-T3 |
| SYS057 | Styrsystem bagagehantering | Vanderlande Vision | OT | Bagagesystem | Anna Sundqvist | K2-R3-T3 |
| SYS058 | Passersystem | Genetec Synergis | OT | Passer- och säkerhetssystem | Yonas Haile | K3-R3-T3 |
| SYS059 | Videoövervakning | Milestone XProtect | OT | Passer- och säkerhetssystem | Johanna Holm | K3-R3-T3 |

## Kolumner i Systemregister.csv

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| System | Systemets namn |
| Zon | Nätverkszon där systemet finns (se sakerhet/README.md) |
| Produkt | Produkt eller fiktivt produktnamn |
| Kategori | Systemkategori |
| Ägande grupp | IT-grupp som äger systemet |
| Systemförvaltare | Ansvarig systemförvaltare på IT |
| E-post systemförvaltare | Systemförvaltarens e-post |
| Mobil systemförvaltare | Systemförvaltarens mobil |
| Kritikalitet | – |
| Säkerhetsklass | Säkerhetsklass enligt säkerhetsskyddslagen (Ingen, 3, 2) |
| Behörighetsroller | Roller som finns i systemet |
| Beställs via | Hur behörigheten beställs |
| Ledtid (dagar) | Ledtid i arbetsdagar från beställning till behörighet |
| KRT-värde | – |
| K | – |
| R | – |
| T | – |
| RSA krävs | – |
| Motivering klassning | – |

## Kolumner i Behorighet_per_roll.csv

| Kolumn | Beskrivning |
| --- | --- |
| Roll (grupp) | IT-grupp som rollen gäller |
| System | Systemets namn |
| Behörighetsroll | Rollen i systemet |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Beställs via | Hur behörigheten beställs |
| Ledtid (dagar) | Ledtid i arbetsdagar från beställning till behörighet |
