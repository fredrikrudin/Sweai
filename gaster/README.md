# Gäster – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

40 påhittade externa personer med konto hos SweDin Airports: 15 leverantörstekniker, 15 konsulter, 8 från flygbolagen och 2 revisorer. Varje gäst har bolag, roll, e-post på bolagets domän, mobil, mobiltyp, MFA, värd på SweDin, gästpaket och giltighetstid. Bolag, personer och adresser är fiktiva; bolagens domäner slutar på `.example` och leder aldrig någonstans.

## Så fungerar gästkonton (fiktivt)

- **Värd:** Varje gäst har en värd på SweDin, en grupp- eller teamledare, som beställer kontot, ansvarar för det och förnyar eller avslutar det.
- **Konto:** Gäster får ett gästkonto i Entra ID (B2B) med inbjudan till sin egen e-postadress. De får aldrig en @swedin.flyg-adress.
- **Giltighet:** Alla gästkonton har ett slutdatum. Värden får en påminnelse 30 dagar innan, och kontot spärras automatiskt dagen efter slutdatum.
- **Säkerhetsskydd:** Gäster som arbetar med system med säkerhetsskydd placeras i säkerhetsklass 3 och behöver genomförd registerkontroll innan de får åtkomst.

## MFA för gäster

| MFA | Antal | Gäller |
| --- | --- | --- |
| Authenticator (nummermatchning) i SweDins katalog | 10 | Flygbolag och revisorer; de registrerar Authenticator mot SweDins katalog första gången de loggar in |
| Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | 17 | Konsultbolag och leverantörer vars egen organisation har godkänd MFA; SweDin litar på deras MFA via cross-tenant-förtroende |
| FIDO2-säkerhetsnyckel (utlånad av SweDin) | 13 | Leverantörer som når system med säkerhetsskydd; nyckeln lånas ut av servicedesk och lämnas tillbaka när uppdraget slutar |

## Gästpaket

| Paket-ID | Paket | För | Innehåll | Attest | Giltighet | Beställningslänk |
| --- | --- | --- | --- | --- | --- | --- |
| PKG-G-LEV | Gästpaket leverantör | Leverantörstekniker som felsöker och underhåller system | Teams (gäst), ServiceNow självservice, fjärråtkomst via CyberArk med tidsbegränsad session | Värd och systemägare; säkerhetschef om systemet har säkerhetsskydd | Högst 12 månader, omprövas var 6:e månad | https://omada.swedin.flyg/paket/PKG-G-LEV |
| PKG-G-KONSULT | Gästpaket konsult | Konsulter i projekt och förvaltning | Teams, e-post-gäståtkomst, Confluence (läsare), ServiceNow (agent), Azure DevOps (basic) | Värd och enhetschef | Högst projektets längd, omprövas var 6:e månad | https://omada.swedin.flyg/paket/PKG-G-KONSULT |
| PKG-G-FLYGBOLAG | Gästpaket flygbolag | Flygbolagens stationspersonal och driftkoordinatorer | Flygbolagsportalen AirlineHub, FIDS (läs), turnaroundplanering (läs), Teams-kanal för störningar | Värd i Flyginformation och skyltning | Kalenderår, omprövas årligen | https://omada.swedin.flyg/paket/PKG-G-FLYGBOLAG |
| PKG-G-REVISION | Gästpaket revision | Revisorer vid IT- och säkerhetsrevision | Confluence (läsare), arkitekturregister (läsare), utvalda rapporter i Power BI | Chef styrning och leverantörer | Revisionens längd, högst 60 dagar | https://omada.swedin.flyg/paket/PKG-G-REVISION |

## Att hantera nu

Gäster som behöver åtgärd den 10 december 2026: konton som har gått ut, konton som ska förnyas och registerkontroller som inte är klara.

| ID | Namn | Bolag | Roll | Värd | Giltig till | Registerkontroll | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| G018 | Niklas Olsen | Molnbyrån | Konsult Azure | Lena Heikkinen | 2027-05-31 | Ej påbörjad | Aktivt |
| G019 | Ingrid Andersen | Nordkonsult IT | Projektledare IT | Ville Heikkinen | 2027-07-19 | Pågår | Inbjudan ej skickad |
| G024 | Elif Petersen | Conveyra Systems | Servicetekniker bagageanläggning | Mikael Bergström | 2027-07-27 | Pågår | Inbjudan ej skickad |
| G025 | Nina Larsen | Conveyra Systems | Servicetekniker bagageanläggning | Mikael Bergström | 2026-11-29 | Genomförd | Utgånget – ska tas bort |
| G026 | Peter Bauer | Conveyra Systems | Leverantörstekniker bagage | Mikael Bergström | 2027-12-30 | Pågår | Inbjudan ej skickad |
| G027 | Sara Olsen | Conveyra Systems | Leverantörstekniker bagage | Mikael Bergström | 2027-06-17 | Pågår | Inbjudan skickad |
| G028 | Michael Olsen | CyberWatch Norden | Säkerhetsanalytiker SOC | Gustav Zielinski | 2027-06-08 | Ej påbörjad | Aktivt |
| G029 | Mohammed Svensson | CyberWatch Norden | Incidenthanterare | Gustav Zielinski | 2027-12-25 | Pågår | Inbjudan ej skickad |
| G030 | Viktor Nguyen | CyberWatch Norden | Incidenthanterare | Gustav Zielinski | 2028-02-03 | Ej påbörjad | Inbjudan ej skickad |
| G031 | Julia Åström | FiberNord Operator | Nätverkstekniker WAN | Erik Lindqvist | 2026-12-01 | Ej aktuell | Utgånget – ska tas bort |
| G033 | Julia Novak | Gatewise Solutions | Leverantörstekniker incheckning | Magnus Khalil | 2027-06-17 | Ej påbörjad | Inbjudan skickad |
| G034 | Pekka Hansen | Gatewise Solutions | Leverantörstekniker incheckning | Magnus Khalil | 2028-01-29 | Pågår | Inbjudan ej skickad |
| G035 | Sanna Ek | Gatewise Solutions | Leverantörstekniker incheckning | Magnus Khalil | 2027-03-22 | Pågår | Inbjudan skickad |
| G038 | Lena Andersen | Lumatech AGL | Servicetekniker banbelysning | Timo Virtanen | 2027-03-01 | Pågår | Aktivt |
| G039 | Sanna Larsen | Revisionsbyrån Granskning | IT-revisor | Ulrika Laaksonen | 2026-12-29 | Ej aktuell | Aktivt – förnyas inom 30 dagar |

## Alla gäster

| ID | Namn | Bolag | Roll | Värd | Giltig till | MFA | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| G001 | Kirsi Holmberg | Hälsinge Air | Driftkoordinator flygbolag | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Inbjudan ej skickad |
| G002 | Maja Åström | Hälsinge Air | Driftkoordinator flygbolag | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Aktivt |
| G003 | Sophie Andersen | Hälsinge Air | Driftkoordinator flygbolag | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Inbjudan skickad |
| G004 | Eva Müller | Nordstjärnan Charter | Stationschef | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Inbjudan ej skickad |
| G005 | Nina Petersen | Nordstjärnan Charter | Driftkoordinator charter | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Aktivt |
| G006 | Peter Svensson | Nordstjärnan Charter | Stationschef | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Aktivt |
| G007 | Ole Lund | Skärgårdsvingar | Driftkoordinator flygbolag | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Inbjudan ej skickad |
| G008 | Sara Dahlberg | Skärgårdsvingar | Driftkoordinator flygbolag | Rahul Reddy | 2027-12-31 | Authenticator (nummermatchning) i SweDins katalog | Aktivt |
| G009 | Stefan Sjögren | Datafabriken | BI-konsult | Dawit Haile | 2027-02-28 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G010 | Tuula Dahlberg | Datafabriken | Dataingenjör | Dawit Haile | 2027-02-20 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G011 | Anders Sjögren | Kodverket Norr | AI-utvecklare | Yasmin Rahman | 2027-08-04 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Inbjudan ej skickad |
| G012 | Fatima Karimi | Kodverket Norr | Testare | Yasmin Rahman | 2027-07-20 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Inbjudan ej skickad |
| G013 | Juha Eriksson | Kodverket Norr | AI-utvecklare | Yasmin Rahman | 2027-02-11 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G014 | Linda García | Kodverket Norr | AI-utvecklare | Yasmin Rahman | 2027-05-28 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G015 | Sanna Haddad | Kodverket Norr | Systemutvecklare | Yasmin Rahman | 2027-01-17 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G016 | Jens Sjögren | Molnbyrån | Konsult Azure | Lena Heikkinen | 2027-07-30 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Inbjudan ej skickad |
| G017 | Mohammed Söderberg | Molnbyrån | Konsult Azure | Lena Heikkinen | 2027-09-22 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G018 | Niklas Olsen | Molnbyrån | Konsult Azure | Lena Heikkinen | 2027-05-31 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G019 | Ingrid Andersen | Nordkonsult IT | Projektledare IT | Ville Heikkinen | 2027-07-19 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Inbjudan ej skickad |
| G020 | Jens García | Nordkonsult IT | Projektledare IT | Ville Heikkinen | 2027-01-27 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G021 | Maja Karimi | Nordkonsult IT | Projektledare IT | Ville Heikkinen | 2027-05-06 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Inbjudan ej skickad |
| G022 | Pekka Nielsen | Nordkonsult IT | Konsult Intune | Ville Heikkinen | 2027-07-09 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Inbjudan ej skickad |
| G023 | Sophie Haddad | Nordkonsult IT | Konsult Entra ID | Ville Heikkinen | 2027-12-08 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G024 | Elif Petersen | Conveyra Systems | Servicetekniker bagageanläggning | Mikael Bergström | 2027-07-27 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan ej skickad |
| G025 | Nina Larsen | Conveyra Systems | Servicetekniker bagageanläggning | Mikael Bergström | 2026-11-29 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Utgånget – ska tas bort |
| G026 | Peter Bauer | Conveyra Systems | Leverantörstekniker bagage | Mikael Bergström | 2027-12-30 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan ej skickad |
| G027 | Sara Olsen | Conveyra Systems | Leverantörstekniker bagage | Mikael Bergström | 2027-06-17 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan skickad |
| G028 | Michael Olsen | CyberWatch Norden | Säkerhetsanalytiker SOC | Gustav Zielinski | 2027-06-08 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Aktivt |
| G029 | Mohammed Svensson | CyberWatch Norden | Incidenthanterare | Gustav Zielinski | 2027-12-25 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan ej skickad |
| G030 | Viktor Nguyen | CyberWatch Norden | Incidenthanterare | Gustav Zielinski | 2028-02-03 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan ej skickad |
| G031 | Julia Åström | FiberNord Operator | Nätverkstekniker WAN | Erik Lindqvist | 2026-12-01 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Utgånget – ska tas bort |
| G032 | Tuula Sjögren | FiberNord Operator | Nätverkstekniker WAN | Erik Lindqvist | 2027-03-12 | Hemorganisationens MFA (godkänd via cross-tenant-förtroende) | Aktivt |
| G033 | Julia Novak | Gatewise Solutions | Leverantörstekniker incheckning | Magnus Khalil | 2027-06-17 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan skickad |
| G034 | Pekka Hansen | Gatewise Solutions | Leverantörstekniker incheckning | Magnus Khalil | 2028-01-29 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan ej skickad |
| G035 | Sanna Ek | Gatewise Solutions | Leverantörstekniker incheckning | Magnus Khalil | 2027-03-22 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Inbjudan skickad |
| G036 | Niklas Bauer | GeoAir Maps | GIS-specialist | Timo Virtanen | 2027-02-11 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Aktivt |
| G037 | Jens Jakobsen | Lumatech AGL | Servicetekniker banbelysning | Timo Virtanen | 2027-10-26 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Aktivt |
| G038 | Lena Andersen | Lumatech AGL | Servicetekniker banbelysning | Timo Virtanen | 2027-03-01 | FIDO2-säkerhetsnyckel (utlånad av SweDin) | Aktivt |
| G039 | Sanna Larsen | Revisionsbyrån Granskning | IT-revisor | Ulrika Laaksonen | 2026-12-29 | Authenticator (nummermatchning) i SweDins katalog | Aktivt – förnyas inom 30 dagar |
| G040 | Stefan Koskinen | Revisionsbyrån Granskning | Säkerhetsrevisor ISO 27001 | Ulrika Laaksonen | 2027-02-28 | Authenticator (nummermatchning) i SweDins katalog | Inbjudan ej skickad |

Alla kolumner finns i `Gaster.csv` och `Gaster.xlsx`, och som bladet Gäster i `02_Organisation_och_system.xlsx`.

## Kolumner

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| Namn | För- och efternamn (fiktivt) |
| Bolag | Gästens fiktiva bolag |
| Typ av bolag | Leverantör, konsultbolag, flygbolag eller revision |
| Roll | Gästens roll i uppdraget |
| E-post | E-postadress, förnamn.efternamn@swedin.flyg för anställda |
| Mobil | Fiktivt mobilnummer, 079-xxxxxxx (ring inte) |
| Mobiltyp | iOS eller Android |
| MFA | MFA-metod enligt roll |
| Kontotyp | Typ av konto |
| Värd på SweDin | Anställd som ansvarar för gästen |
| Värdens e-post | Värdens e-post |
| Värdens mobil | Värdens mobil |
| Värdens grupp | Värdens grupp |
| Placering | Flygplats eller distans |
| Gästpaket | Gästpaket som gästen har |
| Giltig från | Första dag kontot gäller |
| Giltig till | Sista dag kontot gäller |
| Säkerhetsklass | Säkerhetsklass enligt säkerhetsskyddslagen (Ingen, 3, 2) |
| Registerkontroll | Status för registerkontroll |
| Status | Aktuell status |
| Registerkontrollerad | Ja om registerkontrollen är genomförd |
| Datum registerkontroll | Datum då registerkontrollen genomfördes |
| Säkerhetskontrollerad | Ja om säkerhetsprövning eller grundutredning är klar |
| Datum säkerhetskontroll | Datum då säkerhetskontrollen blev klar |
| Badgenummer | Passerkortets nummer, EAN-13 med prefix 29 |
