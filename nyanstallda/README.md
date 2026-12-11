# Nyanställda – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

60 påhittade nyanställda (28 på IT-avdelningen och 32 i grupper som har flyttats till verksamheten) med start mellan 14 december 2026 och 22 mars 2027. Varje person är kopplad till en roll, en närmaste chef från `02_Organisation_och_system.xlsx`, en placering, distansarbete och de behörighetspaket som ska beställas. Alla namn är påhittade.

Läget den 8 december 2026:

- **35 börjar i Edsbyn**, 18 i Bohus och 7 i Öregrund.
- **46 av 60 behöver säkerhetsprövning**, eftersom något av deras paket kräver det.
- **23 ska delvis arbeta hemifrån och behöver VPN**: 16 med profilen Kontor och 7 med profilen Admin. Se [VPN-instruktionen](../vpn/VPN_instruktion.md).
- **52 placeras i säkerhetsklass.** Registerkontrollen är genomförd för 10, pågår för 19 och är inte påbörjad för 23. Se [säkerhetsprövning och registerkontroll](../sakerhetsprovning/Sakerhetsprovning_och_registerkontroll.md).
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

## Registerkontroll inte klar

| ID | Namn | Grupp | Start | Säkerhetsklass | Registerkontroll |
| --- | --- | --- | --- | --- | --- |
| N002 | Elias Hallberg | Klient och arbetsplats | 2027-01-04 | Säkerhetsklass 3 | Ej påbörjad |
| N003 | Paweł Wójcik | Teknisk support i terminal | 2027-01-04 | Säkerhetsklass 3 | Ej påbörjad |
| N004 | Wilma Jonsson | Bagagesystem | 2027-01-04 | Säkerhetsklass 3 | Ej påbörjad |
| N005 | Anton Törnqvist | Nätverk och kommunikation | 2027-01-04 | Säkerhetsklass 3 | Ej påbörjad |
| N007 | Navid Rostami | Integration | 2027-01-04 | Säkerhetsklass 3 | Ej påbörjad |
| N009 | Ebba Ahlberg | Teknisk support i terminal | 2027-01-18 | Säkerhetsklass 3 | Ej påbörjad |
| N010 | Josefin Nordin | Flyginformation och skyltning | 2027-01-18 | Säkerhetsklass 3 | Ej påbörjad |
| N011 | Wilma Edlund | Incheckning och gate | 2027-01-18 | Säkerhetsklass 3 | Pågår |
| N012 | Rasmus Grahn | Driftcentral 24/7 | 2027-01-18 | Säkerhetsklass 3 | Pågår |
| N015 | Albin Edlund | Servicedesk (1st line) | 2027-01-25 | Säkerhetsklass 3 | Ej påbörjad |
| N017 | Lei Liu | Servicedesk (1st line) | 2027-02-01 | Säkerhetsklass 3 | Ej påbörjad |
| N018 | Neha Menon | Teknisk support i terminal | 2027-02-01 | Säkerhetsklass 3 | Ej påbörjad |
| N019 | Anton Malmberg | Identitet och behörighet | 2027-02-01 | Säkerhetsklass 2 | Pågår |
| N020 | Ivana Marković | Nätverk och kommunikation | 2027-02-01 | Säkerhetsklass 3 | Ej påbörjad |
| N021 | Stina Lilja | Arkitektur | 2027-02-01 | Säkerhetsklass 3 | Ej påbörjad |
| N023 | Emilia Rantanen | Servicedesk (1st line) | 2027-02-08 | Säkerhetsklass 3 | Ej påbörjad |
| N024 | Dalia Yassin | Servicedesk (1st line) | 2027-02-08 | Säkerhetsklass 3 | Pågår |
| N025 | Elias Lilja | Bagagesystem | 2027-02-08 | Säkerhetsklass 3 | Pågår |
| N027 | Joel Malmberg | Incheckning och gate | 2027-02-08 | Säkerhetsklass 3 | Ej påbörjad |
| N028 | Bereket Asfaw | Passer- och säkerhetssystem | 2027-02-08 | Säkerhetsklass 3 | Pågår |
| N031 | Alva Wikström | Data, analys och AI | 2027-02-08 | Säkerhetsklass 3 | Ej påbörjad |
| N032 | Maksym Kovalenko | Incheckning och gate | 2027-02-15 | Säkerhetsklass 3 | Pågår |
| N033 | Hugo Edlund | Passer- och säkerhetssystem | 2027-02-15 | Säkerhetsklass 2 | Ej påbörjad |
| N034 | Wilma Persson | Incident och problem | 2027-02-15 | Säkerhetsklass 3 | Ej påbörjad |
| N035 | Alva Hallberg | Driftcentral 24/7 | 2027-02-15 | Säkerhetsklass 3 | Pågår |
| N037 | Ali Hamdan | Server, lagring och moln | 2027-02-22 | Säkerhetsklass 3 | Pågår |
| N038 | Derya Arslan | IT-säkerhet | 2027-02-22 | Säkerhetsklass 2 | Pågår |
| N039 | Tove Nordin | Data, analys och AI | 2027-02-22 | Säkerhetsklass 3 | Pågår |
| N042 | Linus Blomqvist | Servicedesk (1st line) | 2027-03-01 | Säkerhetsklass 3 | Ej påbörjad |
| N043 | Sherzad Mahmoud | Servicedesk (1st line) | 2027-03-01 | Säkerhetsklass 3 | Pågår |
| N044 | Marko Marković | Servicedesk (1st line) | 2027-03-01 | Säkerhetsklass 3 | Pågår |
| N045 | Stina Edlund | Teknisk support i terminal | 2027-03-01 | Säkerhetsklass 3 | Pågår |
| N047 | Stina Törnqvist | Passer- och säkerhetssystem | 2027-03-01 | Säkerhetsklass 2 | Ej påbörjad |
| N048 | Stina Kronqvist | IT-säkerhet | 2027-03-01 | Säkerhetsklass 2 | Pågår |
| N050 | Hugo Lilja | Teknisk support i terminal | 2027-03-08 | Säkerhetsklass 3 | Ej påbörjad |
| N051 | Klara Ahlberg | Bagagesystem | 2027-03-08 | Säkerhetsklass 3 | Ej påbörjad |
| N053 | Tove Törnqvist | Driftcentral 24/7 | 2027-03-08 | Säkerhetsklass 3 | Pågår |
| N054 | Meera Gupta | Nätverk och kommunikation | 2027-03-08 | Säkerhetsklass 3 | Ej påbörjad |
| N055 | Emil Grahn | Server, lagring och moln | 2027-03-15 | Säkerhetsklass 3 | Pågår |
| N056 | Joel Fransson | Integration | 2027-03-15 | Säkerhetsklass 3 | Pågår |
| N057 | Ifrah Jama | Flyginformation och skyltning | 2027-03-22 | Säkerhetsklass 3 | Ej påbörjad |
| N058 | Klara Wikström | Driftcentral 24/7 | 2027-03-22 | Säkerhetsklass 3 | Pågår |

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

| ID | Namn | Titel | Grupp | Närmaste chef | Placering | Startdatum | Beställ senast | Status | Flagga |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| N001 | Marek Wójcik | Konfigurationsansvarig | CMDB och konfiguration | Dariush Tehrani (Teamledare) | Edsbyn | 2026-12-14 | 2026-12-03 | Beställd |  |
| N002 | Elias Hallberg | Intune-specialist | Klient och arbetsplats | Ville Heikkinen (Gruppchef) | Bohus | 2027-01-04 | 2026-12-24 | Ej beställd |  |
| N003 | Paweł Wójcik | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-01-04 | 2026-12-03 | Ej beställd | Försenad |
| N004 | Wilma Jonsson | Automationsingenjör | Bagagesystem | Mikael Bergström (Gruppchef) | Bohus | 2027-01-04 | 2026-12-03 | Ej beställd | Försenad |
| N005 | Anton Törnqvist | Nätverksspecialist | Nätverk och kommunikation | Erik Lindqvist (Gruppchef) | Bohus | 2027-01-04 | 2026-12-03 | Attesterad |  |
| N006 | Hassan Yassin | Systemförvaltare | Ekonomi- och HR-system | Ida Westerlund (Teamledare) | Edsbyn | 2027-01-04 | 2026-12-24 | Ej beställd |  |
| N007 | Navid Rostami | Integrationsutvecklare | Integration | Shirin Farahani (Teamledare) | Edsbyn | 2027-01-04 | 2026-12-10 | Ej beställd | Risk: beställ nu |
| N008 | Hugo Rosén | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-01-11 | 2026-12-17 | Ej beställd |  |
| N009 | Ebba Ahlberg | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-01-18 | 2026-12-17 | Ej beställd |  |
| N010 | Josefin Nordin | Systemförvaltare | Flyginformation och skyltning | Rahul Reddy (Gruppchef) | Edsbyn | 2027-01-18 | 2026-12-24 | Beställd |  |
| N011 | Wilma Edlund | Systemtekniker | Incheckning och gate | Magnus Khalil (Gruppchef) | Öregrund | 2027-01-18 | 2026-12-17 | Ej beställd |  |
| N012 | Rasmus Grahn | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-01-18 | 2026-12-24 | Ej beställd |  |
| N013 | Maksym Shevchenko | AI-specialist | Data, analys och AI | Dawit Haile (Gruppchef) | Edsbyn | 2027-01-18 | 2026-12-24 | Beställd |  |
| N014 | Albin Wikström | Intune-specialist | Klient och arbetsplats | Ville Heikkinen (Gruppchef) | Bohus | 2027-01-25 | 2027-01-14 | Ej beställd |  |
| N015 | Albin Edlund | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-01-25 | 2026-12-31 | Beställd |  |
| N016 | Haris Marković | Säkerhetsskyddsspecialist | IT-säkerhet | Gustav Zielinski (Säkerhetschef IT) | Edsbyn | 2027-01-25 | 2026-12-24 | Ej beställd |  |
| N017 | Lei Liu | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-02-01 | 2027-01-07 | Beställd |  |
| N018 | Neha Menon | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-02-01 | 2026-12-31 | Ej beställd |  |
| N019 | Anton Malmberg | IAM-specialist | Identitet och behörighet | Helena Lindqvist (Teamledare) | Öregrund | 2027-02-01 | 2027-01-21 | Ej beställd |  |
| N020 | Ivana Marković | Nätverksspecialist | Nätverk och kommunikation | Erik Lindqvist (Gruppchef) | Bohus | 2027-02-01 | 2026-12-31 | Ej beställd |  |
| N021 | Stina Lilja | Enterprisearkitekt | Arkitektur | Liban Warsame (Chefsarkitekt) | Öregrund | 2027-02-01 | 2027-01-21 | Ej beställd |  |
| N022 | Wilma Nordin | Testare | Utveckling | Yasmin Rahman (Gruppchef) | Öregrund | 2027-02-01 | 2027-01-21 | Ej beställd |  |
| N023 | Emilia Rantanen | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Bohus | 2027-02-08 | 2027-01-14 | Ej beställd |  |
| N024 | Dalia Yassin | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-02-08 | 2027-01-14 | Ej beställd |  |
| N025 | Elias Lilja | Automationsingenjör | Bagagesystem | Mikael Bergström (Gruppchef) | Edsbyn | 2027-02-08 | 2027-01-07 | Ej beställd |  |
| N026 | Hamza Osman | Systemförvaltare | Flyginformation och skyltning | Rahul Reddy (Gruppchef) | Edsbyn | 2027-02-08 | 2027-01-14 | Ej beställd |  |
| N027 | Joel Malmberg | Systemförvaltare | Incheckning och gate | Magnus Khalil (Gruppchef) | Edsbyn | 2027-02-08 | 2027-01-07 | Ej beställd |  |
| N028 | Bereket Asfaw | Systemtekniker | Passer- och säkerhetssystem | Timo Virtanen (Teamledare) | Edsbyn | 2027-02-08 | 2027-01-07 | Ej beställd |  |
| N029 | Hedvig Kronqvist | Change manager | Ändring och CAB | Sofia Strand (Teamledare) | Edsbyn | 2027-02-08 | 2027-01-28 | Beställd |  |
| N030 | Rebecka Grahn | Drifttekniker server | Server, lagring och moln | Lena Heikkinen (Gruppchef) | Edsbyn | 2027-02-08 | 2027-01-14 | Beställd |  |
| N031 | Alva Wikström | Dataanalytiker | Data, analys och AI | Dawit Haile (Gruppchef) | Bohus | 2027-02-08 | 2027-01-14 | Beställd |  |
| N032 | Maksym Kovalenko | Systemförvaltare | Incheckning och gate | Magnus Khalil (Gruppchef) | Bohus | 2027-02-15 | 2027-01-14 | Ej beställd |  |
| N033 | Hugo Edlund | Systemförvaltare | Passer- och säkerhetssystem | Timo Virtanen (Teamledare) | Bohus | 2027-02-15 | 2027-01-14 | Ej beställd |  |
| N034 | Wilma Persson | Problemansvarig | Incident och problem | Maria Björk (Teamledare) | Edsbyn | 2027-02-15 | 2027-02-04 | Ej beställd |  |
| N035 | Alva Hallberg | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-02-15 | 2027-01-21 | Beställd |  |
| N036 | Daniela Ortega | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-02-22 | 2027-01-28 | Ej beställd |  |
| N037 | Ali Hamdan | Molnspecialist | Server, lagring och moln | Lena Heikkinen (Gruppchef) | Edsbyn | 2027-02-22 | 2027-01-28 | Ej beställd |  |
| N038 | Derya Arslan | Säkerhetsskyddsspecialist | IT-säkerhet | Gustav Zielinski (Säkerhetschef IT) | Edsbyn | 2027-02-22 | 2027-01-21 | Beställd |  |
| N039 | Tove Nordin | Dataanalytiker | Data, analys och AI | Dawit Haile (Gruppchef) | Edsbyn | 2027-02-22 | 2027-01-28 | Ej beställd |  |
| N040 | Sofía Vargas | Testare | Utveckling | Yasmin Rahman (Gruppchef) | Edsbyn | 2027-02-22 | 2027-02-11 | Beställd |  |
| N041 | Ludvig Blomqvist | Intune-specialist | Klient och arbetsplats | Ville Heikkinen (Gruppchef) | Edsbyn | 2027-03-01 | 2027-02-18 | Ej beställd |  |
| N042 | Linus Blomqvist | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-03-01 | 2027-02-04 | Ej beställd |  |
| N043 | Sherzad Mahmoud | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-03-01 | 2027-02-04 | Ej beställd |  |
| N044 | Marko Marković | Servicedesktekniker | Servicedesk (1st line) | Maria Lundgren (Gruppchef) | Edsbyn | 2027-03-01 | 2027-02-04 | Ej beställd |  |
| N045 | Stina Edlund | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Öregrund | 2027-03-01 | 2027-01-28 | Beställd |  |
| N046 | Jussi Nieminen | Automationsingenjör | Bagagesystem | Mikael Bergström (Gruppchef) | Bohus | 2027-03-01 | 2027-01-28 | Ej beställd |  |
| N047 | Stina Törnqvist | Systemtekniker | Passer- och säkerhetssystem | Timo Virtanen (Teamledare) | Bohus | 2027-03-01 | 2027-01-28 | Ej beställd |  |
| N048 | Stina Kronqvist | Säkerhetsanalytiker (SOC) | IT-säkerhet | Gustav Zielinski (Säkerhetschef IT) | Bohus | 2027-03-01 | 2027-01-28 | Ej beställd |  |
| N049 | Klara Edlund | Mobilitetsspecialist | Mobila enheter | Nikola Petrović (Teamledare) | Bohus | 2027-03-08 | 2027-02-25 | Ej beställd |  |
| N050 | Hugo Lilja | Fälttekniker | Teknisk support i terminal | Aino Virtanen (Gruppchef) | Bohus | 2027-03-08 | 2027-02-04 | Ej beställd |  |
| N051 | Klara Ahlberg | Systemtekniker bagage | Bagagesystem | Mikael Bergström (Gruppchef) | Bohus | 2027-03-08 | 2027-02-04 | Beställd |  |
| N052 | Jussi Rantanen | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-03-08 | 2027-02-11 | Ej beställd |  |
| N053 | Tove Törnqvist | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-03-08 | 2027-02-11 | Beställd |  |
| N054 | Meera Gupta | Nätverkstekniker | Nätverk och kommunikation | Erik Lindqvist (Gruppchef) | Öregrund | 2027-03-08 | 2027-02-04 | Ej beställd |  |
| N055 | Emil Grahn | Drifttekniker server | Server, lagring och moln | Lena Heikkinen (Gruppchef) | Edsbyn | 2027-03-15 | 2027-02-18 | Beställd |  |
| N056 | Joel Fransson | Integrationsutvecklare | Integration | Shirin Farahani (Teamledare) | Öregrund | 2027-03-15 | 2027-02-18 | Beställd |  |
| N057 | Ifrah Jama | Systemförvaltare | Flyginformation och skyltning | Rahul Reddy (Gruppchef) | Edsbyn | 2027-03-22 | 2027-02-25 | Beställd |  |
| N058 | Klara Wikström | Driftoperatör | Driftcentral 24/7 | Hao Li (Gruppchef) | Edsbyn | 2027-03-22 | 2027-02-25 | Beställd |  |
| N059 | Lauri Lehtonen | IAM-specialist | Identitet och behörighet | Helena Lindqvist (Teamledare) | Edsbyn | 2027-03-22 | 2027-03-11 | Beställd |  |
| N060 | Aditya Menon | Systemutvecklare | Utveckling | Yasmin Rahman (Gruppchef) | Edsbyn | 2027-03-22 | 2027-03-11 | Beställd |  |

Alla kolumner finns i `Nyanstallda.csv` och `Nyanstallda.xlsx`.

## Kolumner

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| Namn | För- och efternamn (fiktivt) |
| Titel | Befattning |
| Enhet | Enhet på IT eller avdelning |
| Grupp | Grupp eller avdelning |
| Närmaste chef | Närmaste chef |
| Placering | Flygplats eller distans |
| Startdatum | Första arbetsdag för nyanställd |
| Paket att beställa | Behörighetspaket som ska beställas |
| Längsta ledtid (dagar) | Längsta ledtiden bland behörigheterna, i arbetsdagar |
| Säkerhetsprövning | Om säkerhetsprövning krävs (Ja/Nej) |
| Beställ senast | Sista dag för beställning (startdatum minus ledtid och två dagar för attest) |
| Status beställning | Status för beställningen av paket |
| Flagga | Varning om beställningen är sen eller måste göras inom en vecka |
| Distansarbete | Om och hur mycket personen arbetar hemifrån |
| VPN-profil | VPN-profil: Kontor, Admin eller – |
| Säkerhetsklass | Säkerhetsklass enligt säkerhetsskyddslagen (Ingen, 3, 2) |
| Registerkontroll | Status för registerkontroll |
| E-post | E-postadress, förnamn.efternamn@swedin.flyg för anställda |
| Mobil | Fiktivt mobilnummer, 079-xxxxxxx (ring inte) |
| Mobiltyp | iOS eller Android |
| MFA | MFA-metod enligt roll |
| Chefens e-post | Chefens e-post |
| Chefens mobil | Chefens mobil |
| Registerkontrollerad | Ja om registerkontrollen är genomförd |
| Datum registerkontroll | Datum då registerkontrollen genomfördes |
| Säkerhetskontrollerad | Ja om säkerhetsprövning eller grundutredning är klar |
| Datum säkerhetskontroll | Datum då säkerhetskontrollen blev klar |
| Badgenummer | Passerkortets nummer, EAN-13 med prefix 29 |
| Sys-adm-konto | Om personen har ett separat adminkonto (Ja/Nej) |
| Sys-adm-adress | Adminkontots adress, fornamn.efternamn@swedin.onmicro.flyg |
| Licens | Microsoft 365-licens (E5 eller F3) |
| Licens adm-konto | Licens på adminkontot (Entra ID P1) |
| Kostnadsställe | Kostnadsställe, KS-41xx för IT och KS-51xx för verksamheten |
| Anställningsform | Tillsvidare, visstid, provanställning eller säsongsanställning |
| Omfattning | Heltid eller deltid |
| Slutdatum | Sista anställningsdag, om personen slutar |
| Avslutsorsak | Orsak till avslut |
| Planerat rollbyte | Planerat byte av grupp och datum |
| Anställningsdatum | Första anställningsdag |
