# Nyanställda på IT – SweDin Airports

60 påhittade nyanställda med start mellan 14 december 2026 och 22 mars 2027. Varje person är kopplad till en roll, en närmaste chef från `02_Organisation_och_system.xlsx`, en placering, distansarbete och de behörighetspaket som ska beställas. Alla namn är påhittade.

Läget den 8 december 2026:

- **35 börjar i Edsbyn**, 18 i Bohus och 7 i Öregrund.
- **46 av 60 behöver säkerhetsprövning**, eftersom något av deras paket kräver det.
- **23 ska delvis arbeta hemifrån och behöver VPN**: 16 med profilen Kontor och 7 med profilen Admin. Se [VPN-instruktionen](../vpn/VPN_instruktion.md).
- **39 har inga paket beställda ännu.**
- **3 är flaggade** för att beställningen är försenad eller måste göras inom en vecka.

"Beställ senast" räknas som startdatum minus paketens längsta ledtid i arbetsdagar, plus två dagar för attest.

Listan är kopplad till 007 som kunskapskällan "Nyanställda". En nyanställd kan skriva sitt namn eller ID och få sin egen checklista, och en chef kan se vilka av sina nyanställda som har sena beställningar. Allt är fiktivt. I verklig drift skulle identitet och chef hämtas från Entra ID och HR-systemet.

Samma data finns som `Nyanstallda.csv` och `Nyanstallda.xlsx`.

## Flaggade

| ID | Namn | Grupp | Chef | Start | Beställ senast | Status | Flagga |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N003 | Paweł Wójcik | Teknisk support i terminal | Aino Virtanen (Gruppchef) | 2027-01-04 | 2026-12-03 | Ej beställd | Försenad |
| N004 | Wilma Jonsson | Bagagesystem | Mikael Bergström (Gruppchef) | 2027-01-04 | 2026-12-03 | Ej beställd | Försenad |
| N007 | Navid Rostami | Integration | Shirin Farahani (Teamledare) | 2027-01-04 | 2026-12-10 | Ej beställd | Risk: beställ nu |

## Arbetar hemifrån (VPN)

| ID | Namn | Grupp | Distansarbete | VPN-profil | Start |
| --- | --- | --- | --- | --- | --- |
| N002 | Elias Hallberg | Klient och arbetsplats | Hemma 2 dagar/vecka | Admin | 2027-01-04 |
| N005 | Anton Törnqvist | Nätverk och kommunikation | Hemma 2 dagar/vecka | Admin | 2027-01-04 |
| N006 | Hassan Yassin | Ekonomi- och HR-system | Hemma 2 dagar/vecka | Kontor | 2027-01-04 |
| N013 | Maksym Shevchenko | Data, analys och AI | Hemma 2 dagar/vecka | Kontor | 2027-01-18 |
| N014 | Albin Wikström | Klient och arbetsplats | Hemma 2 dagar/vecka | Admin | 2027-01-25 |
| N015 | Albin Edlund | Servicedesk (1st line) | Hemma 2 dagar/vecka | Kontor | 2027-01-25 |
| N016 | Haris Marković | IT-säkerhet | Hemma 2 dagar/vecka | Kontor | 2027-01-25 |
| N017 | Lei Liu | Servicedesk (1st line) | Hemma 3–4 dagar/vecka | Kontor | 2027-02-01 |
| N019 | Anton Malmberg | Identitet och behörighet | Hemma 2 dagar/vecka | Admin | 2027-02-01 |
| N020 | Ivana Marković | Nätverk och kommunikation | Hemma 2 dagar/vecka | Admin | 2027-02-01 |
| N022 | Wilma Nordin | Utveckling | Hemma 3–4 dagar/vecka | Kontor | 2027-02-01 |
| N023 | Emilia Rantanen | Servicedesk (1st line) | Hemma 2 dagar/vecka | Kontor | 2027-02-08 |
| N024 | Dalia Yassin | Servicedesk (1st line) | Hemma 3–4 dagar/vecka | Kontor | 2027-02-08 |
| N029 | Hedvig Kronqvist | Ändring och CAB | Hemma 2 dagar/vecka | Kontor | 2027-02-08 |
| N034 | Wilma Persson | Incident och problem | Hemma 2 dagar/vecka | Kontor | 2027-02-15 |
| N036 | Daniela Ortega | Servicedesk (1st line) | Hemma 2 dagar/vecka | Kontor | 2027-02-22 |
| N038 | Derya Arslan | IT-säkerhet | Hemma 2 dagar/vecka | Kontor | 2027-02-22 |
| N039 | Tove Nordin | Data, analys och AI | Hemma 2 dagar/vecka | Kontor | 2027-02-22 |
| N040 | Sofía Vargas | Utveckling | Hemma 2 dagar/vecka | Kontor | 2027-02-22 |
| N048 | Stina Kronqvist | IT-säkerhet | Hemma 3–4 dagar/vecka | Kontor | 2027-03-01 |
| N054 | Meera Gupta | Nätverk och kommunikation | Hemma 2 dagar/vecka | Admin | 2027-03-08 |
| N055 | Emil Grahn | Server, lagring och moln | Hemma 3–4 dagar/vecka | Admin | 2027-03-15 |
| N060 | Aditya Menon | Utveckling | Hemma 3–4 dagar/vecka | Kontor | 2027-03-22 |

## Per grupp

| Grupp | Antal | Närmaste chef |
| --- | --- | --- |
| Servicedesk (1st line) | 9 | Maria Lundgren (Gruppchef) |
| Teknisk support i terminal | 5 | Aino Virtanen (Gruppchef) |
| Driftcentral 24/7 | 5 | Hao Li (Gruppchef) |
| Bagagesystem | 4 | Mikael Bergström (Gruppchef) |
| Klient och arbetsplats | 3 | Ville Heikkinen (Gruppchef) |
| Nätverk och kommunikation | 3 | Erik Lindqvist (Gruppchef) |
| Flyginformation och skyltning | 3 | Rahul Reddy (Gruppchef) |
| Incheckning och gate | 3 | Magnus Khalil (Gruppchef) |
| Data, analys och AI | 3 | Dawit Haile (Gruppchef) |
| IT-säkerhet | 3 | Gustav Zielinski (Säkerhetschef IT) |
| Utveckling | 3 | Yasmin Rahman (Gruppchef) |
| Passer- och säkerhetssystem | 3 | Timo Virtanen (Teamledare) |
| Server, lagring och moln | 3 | Lena Heikkinen (Gruppchef) |
| Integration | 2 | Shirin Farahani (Teamledare) |
| Identitet och behörighet | 2 | Helena Lindqvist (Teamledare) |
| CMDB och konfiguration | 1 | Dariush Tehrani (Teamledare) |
| Ekonomi- och HR-system | 1 | Ida Westerlund (Teamledare) |
| Arkitektur | 1 | Liban Warsame (Chefsarkitekt) |
| Ändring och CAB | 1 | Sofia Strand (Teamledare) |
| Incident och problem | 1 | Maria Björk (Teamledare) |
| Mobila enheter | 1 | Nikola Petrović (Teamledare) |

## Alla 60

| ID | Namn | Titel | Grupp | Närmaste chef | Placering | Start | Paket | Ledtid | Säkerhetsprövning | Beställ senast | Status | Flagga | Distansarbete | VPN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| N001 | Marek Wójcik | Konfigurationsansvarig | CMDB och konfiguration | Dariush Tehrani (Teamledare) | Edsbyn | 2026-12-14 | PKG-GRUND-IT, PKG-R-CMDB, PKG-P-EDS | 5 | Nej | 2026-12-03 | Beställd | – | Nej | – |
| N002 | Elias Hallberg | Intune-specialist | Klient och arbetsplats | Ville Heikkinen (Gruppchef) | Bohus | 2027-01-04 | PKG-GRUND-IT, PKG-R-KLI, PKG-P-BOH, PKG-T-ADMIN, PKG-T-VPN, PKG-T-VPN-ADMIN | 5 | Nej | 2026-12-24 | Ej beställd | – | Hemma 2 dagar/vecka | Admin |
| N003 | Paweł Wójcik | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-01-04 | PKG-GRUND-IT, PKG-R-TERM, PKG-P-BOH, PKG-T-FLYGSIDA | 20 | Ja | 2026-12-03 | Ej beställd | Försenad | Nej | – |
| N004 | Wilma Jonsson | Automationsingenjör | Bagagesystem | Mikael Bergström (Gruppchef) | Bohus | 2027-01-04 | PKG-GRUND-IT, PKG-R-BAG, PKG-P-BOH, PKG-T-JOUR, PKG-T-FLYGSIDA | 20 | Ja | 2026-12-03 | Ej beställd | Försenad | Nej | – |
| N005 | Anton Törnqvist | Nätverksspecialist | Nätverk och kommunikation | Erik Lindqvist (Gruppchef) | Bohus | 2027-01-04 | PKG-GRUND-IT, PKG-R-NAT, PKG-P-BOH, PKG-T-ADMIN, PKG-T-JOUR, PKG-T-FLYGSIDA, PKG-T-VPN, PKG-T-VPN-ADMIN | 20 | Ja | 2026-12-03 | Attesterad | – | Hemma 2 dagar/vecka | Admin |
| N006 | Hassan Yassin | Systemförvaltare | Ekonomi- och HR-system | Ida Westerlund (Teamledare) | Edsbyn | 2027-01-04 | PKG-GRUND-IT, PKG-R-EKHR, PKG-P-EDS, PKG-T-VPN | 5 | Nej | 2026-12-24 | Ej beställd | – | Hemma 2 dagar/vecka | Kontor |
| N007 | Navid Rostami | Integrationsutvecklare | Integration | Shirin Farahani (Teamledare) | Edsbyn | 2027-01-04 | PKG-GRUND-IT, PKG-R-INT, PKG-P-EDS | 15 | Ja | 2026-12-10 | Ej beställd | Risk: beställ nu | Nej | – |
| N008 | Hugo Rosén | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-01-11 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2026-12-17 | Ej beställd | – | Nej | – |
| N009 | Ebba Ahlberg | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-01-18 | PKG-GRUND-IT, PKG-R-TERM, PKG-P-BOH, PKG-T-FLYGSIDA | 20 | Ja | 2026-12-17 | Ej beställd | – | Nej | – |
| N010 | Josefin Nordin | Systemförvaltare | Flyginformation och skyltning | Rahul Reddy (Gruppchef) | Edsbyn | 2027-01-18 | PKG-GRUND-IT, PKG-R-FIS, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2026-12-24 | Beställd | – | Nej | – |
| N011 | Wilma Edlund | Systemtekniker | Incheckning och gate | Magnus Khalil (Gruppchef) | Öregrund | 2027-01-18 | PKG-GRUND-IT, PKG-R-GATE, PKG-P-ORE, PKG-T-FLYGSIDA | 20 | Ja | 2026-12-17 | Ej beställd | – | Nej | – |
| N012 | Rasmus Grahn | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-01-18 | PKG-GRUND-IT, PKG-R-DC, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2026-12-24 | Ej beställd | – | Nej | – |
| N013 | Maksym Shevchenko | AI-specialist | Data, analys och AI | Dawit Haile (Gruppchef) | Edsbyn | 2027-01-18 | PKG-GRUND-IT, PKG-R-DATA, PKG-P-EDS, PKG-T-AI, PKG-T-VPN | 15 | Ja | 2026-12-24 | Beställd | – | Hemma 2 dagar/vecka | Kontor |
| N014 | Albin Wikström | Intune-specialist | Klient och arbetsplats | Ville Heikkinen (Gruppchef) | Bohus | 2027-01-25 | PKG-GRUND-IT, PKG-R-KLI, PKG-P-BOH, PKG-T-ADMIN, PKG-T-VPN, PKG-T-VPN-ADMIN | 5 | Nej | 2027-01-14 | Ej beställd | – | Hemma 2 dagar/vecka | Admin |
| N015 | Albin Edlund | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-01-25 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR, PKG-T-VPN | 15 | Ja | 2026-12-31 | Beställd | – | Hemma 2 dagar/vecka | Kontor |
| N016 | Haris Marković | Säkerhetsskyddsspecialist | IT-säkerhet | Gustav Zielinski (Säkerhetschef IT) | Edsbyn | 2027-01-25 | PKG-GRUND-IT, PKG-R-SEC, PKG-P-EDS, PKG-T-KRIS, PKG-T-VPN | 20 | Ja | 2026-12-24 | Ej beställd | – | Hemma 2 dagar/vecka | Kontor |
| N017 | Lei Liu | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-02-01 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR, PKG-T-VPN | 15 | Ja | 2027-01-07 | Beställd | – | Hemma 3–4 dagar/vecka | Kontor |
| N018 | Neha Menon | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-02-01 | PKG-GRUND-IT, PKG-R-TERM, PKG-P-BOH, PKG-T-FLYGSIDA | 20 | Ja | 2026-12-31 | Ej beställd | – | Nej | – |
| N019 | Anton Malmberg | IAM-specialist | Identitet och behörighet | Helena Lindqvist (Teamledare) | Öregrund | 2027-02-01 | PKG-GRUND-IT, PKG-R-IAM, PKG-P-ORE, PKG-T-ADMIN, PKG-T-VPN, PKG-T-VPN-ADMIN | 5 | Nej | 2027-01-21 | Ej beställd | – | Hemma 2 dagar/vecka | Admin |
| N020 | Ivana Marković | Nätverksspecialist | Nätverk och kommunikation | Erik Lindqvist (Gruppchef) | Bohus | 2027-02-01 | PKG-GRUND-IT, PKG-R-NAT, PKG-P-BOH, PKG-T-ADMIN, PKG-T-JOUR, PKG-T-FLYGSIDA, PKG-T-VPN, PKG-T-VPN-ADMIN | 20 | Ja | 2026-12-31 | Ej beställd | – | Hemma 2 dagar/vecka | Admin |
| N021 | Stina Lilja | Enterprisearkitekt | Arkitektur | Liban Warsame (Chefsarkitekt) | Öregrund | 2027-02-01 | PKG-GRUND-IT, PKG-R-ARK, PKG-P-ORE | 5 | Nej | 2027-01-21 | Ej beställd | – | Nej | – |
| N022 | Wilma Nordin | Testare | Utveckling | Yasmin Rahman (Gruppchef) | Öregrund | 2027-02-01 | PKG-GRUND-IT, PKG-R-DEV, PKG-P-ORE, PKG-T-VPN | 5 | Nej | 2027-01-21 | Ej beställd | – | Hemma 3–4 dagar/vecka | Kontor |
| N023 | Emilia Rantanen | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Bohus | 2027-02-08 | PKG-GRUND-IT, PKG-R-SD, PKG-P-BOH, PKG-T-JOUR, PKG-T-VPN | 15 | Ja | 2027-01-14 | Ej beställd | – | Hemma 2 dagar/vecka | Kontor |
| N024 | Dalia Yassin | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-02-08 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR, PKG-T-VPN | 15 | Ja | 2027-01-14 | Ej beställd | – | Hemma 3–4 dagar/vecka | Kontor |
| N025 | Elias Lilja | Automationsingenjör | Bagagesystem | Mikael Bergström (Gruppchef) | Edsbyn | 2027-02-08 | PKG-GRUND-IT, PKG-R-BAG, PKG-P-EDS, PKG-T-JOUR, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-07 | Ej beställd | – | Nej | – |
| N026 | Hamza Osman | Systemförvaltare | Flyginformation och skyltning | Rahul Reddy (Gruppchef) | Edsbyn | 2027-02-08 | PKG-GRUND-IT, PKG-R-FIS, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-01-14 | Ej beställd | – | Nej | – |
| N027 | Joel Malmberg | Systemförvaltare | Incheckning och gate | Magnus Khalil (Gruppchef) | Edsbyn | 2027-02-08 | PKG-GRUND-IT, PKG-R-GATE, PKG-P-EDS, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-07 | Ej beställd | – | Nej | – |
| N028 | Bereket Asfaw | Systemtekniker | Passer- och säkerhetssystem | Timo Virtanen (Teamledare) | Edsbyn | 2027-02-08 | PKG-GRUND-IT, PKG-R-PASS, PKG-P-EDS, PKG-T-ADMIN, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-07 | Ej beställd | – | Nej | – |
| N029 | Hedvig Kronqvist | Change manager | Ändring och CAB | Sofia Strand (Teamledare) | Edsbyn | 2027-02-08 | PKG-GRUND-IT, PKG-R-CHG, PKG-P-EDS, PKG-T-CAB, PKG-T-VPN | 5 | Nej | 2027-01-28 | Beställd | – | Hemma 2 dagar/vecka | Kontor |
| N030 | Rebecka Grahn | Drifttekniker server | Server, lagring och moln | Lena Heikkinen (Gruppchef) | Edsbyn | 2027-02-08 | PKG-GRUND-IT, PKG-R-SRV, PKG-P-EDS, PKG-T-ADMIN, PKG-T-JOUR | 15 | Ja | 2027-01-14 | Beställd | – | Nej | – |
| N031 | Alva Wikström | Dataanalytiker | Data, analys och AI | Dawit Haile (Gruppchef) | Bohus | 2027-02-08 | PKG-GRUND-IT, PKG-R-DATA, PKG-P-BOH, PKG-T-AI | 15 | Ja | 2027-01-14 | Beställd | – | Nej | – |
| N032 | Maksym Kovalenko | Systemförvaltare | Incheckning och gate | Magnus Khalil (Gruppchef) | Bohus | 2027-02-15 | PKG-GRUND-IT, PKG-R-GATE, PKG-P-BOH, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-14 | Ej beställd | – | Nej | – |
| N033 | Hugo Edlund | Systemförvaltare | Passer- och säkerhetssystem | Timo Virtanen (Teamledare) | Bohus | 2027-02-15 | PKG-GRUND-IT, PKG-R-PASS, PKG-P-BOH, PKG-T-ADMIN, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-14 | Ej beställd | – | Nej | – |
| N034 | Wilma Persson | Problemansvarig | Incident och problem | Maria Björk (Teamledare) | Edsbyn | 2027-02-15 | PKG-GRUND-IT, PKG-R-INC, PKG-P-EDS, PKG-T-VPN | 5 | Nej | 2027-02-04 | Ej beställd | – | Hemma 2 dagar/vecka | Kontor |
| N035 | Alva Hallberg | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-02-15 | PKG-GRUND-IT, PKG-R-DC, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-01-21 | Beställd | – | Nej | – |
| N036 | Daniela Ortega | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-02-22 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR, PKG-T-VPN | 15 | Ja | 2027-01-28 | Ej beställd | – | Hemma 2 dagar/vecka | Kontor |
| N037 | Ali Hamdan | Molnspecialist | Server, lagring och moln | Lena Heikkinen (Gruppchef) | Edsbyn | 2027-02-22 | PKG-GRUND-IT, PKG-R-SRV, PKG-P-EDS, PKG-T-ADMIN, PKG-T-JOUR | 15 | Ja | 2027-01-28 | Ej beställd | – | Nej | – |
| N038 | Derya Arslan | Säkerhetsskyddsspecialist | IT-säkerhet | Gustav Zielinski (Säkerhetschef IT) | Edsbyn | 2027-02-22 | PKG-GRUND-IT, PKG-R-SEC, PKG-P-EDS, PKG-T-KRIS, PKG-T-VPN | 20 | Ja | 2027-01-21 | Beställd | – | Hemma 2 dagar/vecka | Kontor |
| N039 | Tove Nordin | Dataanalytiker | Data, analys och AI | Dawit Haile (Gruppchef) | Edsbyn | 2027-02-22 | PKG-GRUND-IT, PKG-R-DATA, PKG-P-EDS, PKG-T-AI, PKG-T-VPN | 15 | Ja | 2027-01-28 | Ej beställd | – | Hemma 2 dagar/vecka | Kontor |
| N040 | Sofía Vargas | Testare | Utveckling | Yasmin Rahman (Gruppchef) | Edsbyn | 2027-02-22 | PKG-GRUND-IT, PKG-R-DEV, PKG-P-EDS, PKG-T-VPN | 5 | Nej | 2027-02-11 | Beställd | – | Hemma 2 dagar/vecka | Kontor |
| N041 | Ludvig Blomqvist | Intune-specialist | Klient och arbetsplats | Ville Heikkinen (Gruppchef) | Edsbyn | 2027-03-01 | PKG-GRUND-IT, PKG-R-KLI, PKG-P-EDS, PKG-T-ADMIN | 5 | Nej | 2027-02-18 | Ej beställd | – | Nej | – |
| N042 | Linus Blomqvist | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-03-01 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-02-04 | Ej beställd | – | Nej | – |
| N043 | Sherzad Mahmoud | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-03-01 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-02-04 | Ej beställd | – | Nej | – |
| N044 | Marko Marković | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-03-01 | PKG-GRUND-IT, PKG-R-SD, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-02-04 | Ej beställd | – | Nej | – |
| N045 | Stina Edlund | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Öregrund | 2027-03-01 | PKG-GRUND-IT, PKG-R-TERM, PKG-P-ORE, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-28 | Beställd | – | Nej | – |
| N046 | Jussi Nieminen | Automationsingenjör | Bagagesystem | Mikael Bergström (Gruppchef) | Bohus | 2027-03-01 | PKG-GRUND-IT, PKG-R-BAG, PKG-P-BOH, PKG-T-JOUR, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-28 | Ej beställd | – | Nej | – |
| N047 | Stina Törnqvist | Systemtekniker | Passer- och säkerhetssystem | Timo Virtanen (Teamledare) | Bohus | 2027-03-01 | PKG-GRUND-IT, PKG-R-PASS, PKG-P-BOH, PKG-T-ADMIN, PKG-T-FLYGSIDA | 20 | Ja | 2027-01-28 | Ej beställd | – | Nej | – |
| N048 | Stina Kronqvist | Säkerhetsanalytiker (SOC) | IT-säkerhet | Gustav Zielinski (Säkerhetschef IT) | Bohus | 2027-03-01 | PKG-GRUND-IT, PKG-R-SEC, PKG-P-BOH, PKG-T-KRIS, PKG-T-VPN | 20 | Ja | 2027-01-28 | Ej beställd | – | Hemma 3–4 dagar/vecka | Kontor |
| N049 | Klara Edlund | Mobilitetsspecialist | Mobila enheter | Nikola Petrović (Teamledare) | Bohus | 2027-03-08 | PKG-GRUND-IT, PKG-R-MOB, PKG-P-BOH | 5 | Nej | 2027-02-25 | Ej beställd | – | Nej | – |
| N050 | Hugo Lilja | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-03-08 | PKG-GRUND-IT, PKG-R-TERM, PKG-P-BOH, PKG-T-FLYGSIDA | 20 | Ja | 2027-02-04 | Ej beställd | – | Nej | – |
| N051 | Klara Ahlberg | Systemtekniker bagage | Bagagesystem | Mikael Bergström (Gruppchef) | Bohus | 2027-03-08 | PKG-GRUND-IT, PKG-R-BAG, PKG-P-BOH, PKG-T-JOUR, PKG-T-FLYGSIDA | 20 | Ja | 2027-02-04 | Beställd | – | Nej | – |
| N052 | Jussi Rantanen | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-03-08 | PKG-GRUND-IT, PKG-R-DC, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-02-11 | Ej beställd | – | Nej | – |
| N053 | Tove Törnqvist | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-03-08 | PKG-GRUND-IT, PKG-R-DC, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-02-11 | Beställd | – | Nej | – |
| N054 | Meera Gupta | Nätverkstekniker | Nätverk och kommunikation | Erik Lindqvist (Gruppchef) | Öregrund | 2027-03-08 | PKG-GRUND-IT, PKG-R-NAT, PKG-P-ORE, PKG-T-ADMIN, PKG-T-JOUR, PKG-T-FLYGSIDA, PKG-T-VPN, PKG-T-VPN-ADMIN | 20 | Ja | 2027-02-04 | Ej beställd | – | Hemma 2 dagar/vecka | Admin |
| N055 | Emil Grahn | Drifttekniker server | Server, lagring och moln | Lena Heikkinen (Gruppchef) | Edsbyn | 2027-03-15 | PKG-GRUND-IT, PKG-R-SRV, PKG-P-EDS, PKG-T-ADMIN, PKG-T-JOUR, PKG-T-VPN, PKG-T-VPN-ADMIN | 15 | Ja | 2027-02-18 | Beställd | – | Hemma 3–4 dagar/vecka | Admin |
| N056 | Joel Fransson | Integrationsutvecklare | Integration | Shirin Farahani (Teamledare) | Öregrund | 2027-03-15 | PKG-GRUND-IT, PKG-R-INT, PKG-P-ORE | 15 | Ja | 2027-02-18 | Beställd | – | Nej | – |
| N057 | Ifrah Jama | Systemförvaltare | Flyginformation och skyltning | Rahul Reddy (Gruppchef) | Edsbyn | 2027-03-22 | PKG-GRUND-IT, PKG-R-FIS, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-02-25 | Beställd | – | Nej | – |
| N058 | Klara Wikström | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-03-22 | PKG-GRUND-IT, PKG-R-DC, PKG-P-EDS, PKG-T-JOUR | 15 | Ja | 2027-02-25 | Beställd | – | Nej | – |
| N059 | Lauri Lehtonen | IAM-specialist | Identitet och behörighet | Helena Lindqvist (Teamledare) | Edsbyn | 2027-03-22 | PKG-GRUND-IT, PKG-R-IAM, PKG-P-EDS, PKG-T-ADMIN | 5 | Nej | 2027-03-11 | Beställd | – | Nej | – |
| N060 | Aditya Menon | Systemutvecklare | Utveckling | Yasmin Rahman (Gruppchef) | Edsbyn | 2027-03-22 | PKG-GRUND-IT, PKG-R-DEV, PKG-P-EDS, PKG-T-VPN | 5 | Nej | 2027-03-11 | Beställd | – | Hemma 3–4 dagar/vecka | Kontor |
