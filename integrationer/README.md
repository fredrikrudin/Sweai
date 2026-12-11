# Integrationer och API:er mot affärssystem och HR-system – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

SweDins affärssystem (SYS043 SAP S/4HANA) och HR-system (SYS044 Workday HCM) utbyter data med tio externa tjänster via API:er. All trafik går genom SweDins API-gateway och integrationsplattformen (SYS038 MuleSoft och SYS039 Azure Logic Apps). Integrationerna förvaltas av gruppen Integration i avdelningen Digitalisering och verksamhetssystem, med Dilan Barzani som systemförvaltare (dilan.barzani@swedin.flyg). Systemförvaltare för SAP är Gustav Sjöberg och för Workday Karl Holm.

- `Integrationer_API.csv` innehåller alla tio API:er med samtliga kolumner.
- `Interna_floden.csv` innehåller de interna flödena som de externa integrationerna bygger på.
- Säkerhetstesterna ST29–ST34 finns i [sakerhet/Sakerhetstester.md](../sakerhet/Sakerhetstester.md).

## Arkitektur

```
Extern tjänst (INTERNET)
   │  TLS 1.3 + mTLS, OAuth 2.0
   ▼
DMZ: WAF och API-gateway (api.swedin.flyg, Azure API Management)
   │  ny TLS-session, mTLS, bara godkända API:er och IP-intervall
   ▼
SERVER: MuleSoft (SYS038)  ◄──►  MOLN: Logic Apps (SYS039), Key Vault (HSM)
   │  OData/RFC över TLS, SAP Cloud Connector
   ▼
SERVER: SAP S/4HANA (SYS043)        MOLN: Workday (SYS044)
```

- Externa system når aldrig SAP eller Workday direkt. API-gatewayen i DMZ avslutar den externa TLS-sessionen, kontrollerar certifikat, token, schema och anropsgränser, och öppnar en ny krypterad session mot MuleSoft i zonen SERVER.
- Utgående anrop från MuleSoft går via en utgående proxy i DMZ till en tillåtlista med leverantörernas adresser.
- Flödesmatrisen tillåter bara DMZ → SERVER på port 443 till MuleSoft, se [nätverkszoner](../sakerhet/README.md).

## Externa API:er

| ID | Externt system | Syfte | SweDin-system | Riktning | Autentisering | KRT | Kritikalitet |
| --- | --- | --- | --- | --- | --- | --- | --- |
| API001 | Nordbanken Corporate API | Betalningar till leverantörer och kontoutdrag | SYS043 Affärssystem | Ut och in | OAuth 2.0 client credentials med private_key_jwt och mTLS-bundna token (RFC 8705) | K3-R3-T2 | Kritisk |
| API002 | FakturaNod Peppol-accesspunkt | Ta emot och skicka e-fakturor via Peppol | SYS043 Affärssystem, SYS046 E-handel och inköp | Ut och in | OAuth 2.0 client credentials (private_key_jwt); webhook verifieras med HMAC-SHA256 och tidsstämpel | K2-R3-T2 | Stödjande |
| API003 | AeroClear avgiftsclearing | Clearing av flygplatsavgifter med flygbolagen | SYS043 Affärssystem (via FLY027 Flygplatsavgifter och debitering) | Ut och in | OAuth 2.0 client credentials med mTLS | K2-R3-T2 | Stödjande |
| API004 | CreditScope leverantörskontroll | Kreditupplysning och sanktionskontroll av nya leverantörer | SYS043 Affärssystem, SAAS VendorVault | Ut | API-nyckel i header plus IP-tillåtlista; nyckeln ligger i Key Vault och roteras var 90:e dag | K2-R2-T1 | Stödjande |
| API005 | ExpenseJet utlägg och resor | Utlägg, reseräkningar och kortinköp | SYS043 Affärssystem, SYS044 HR-system | Ut och in | OAuth 2.0 client credentials; SCIM-token från Entra ID; SSO med SAML | K2-R2-T1 | Stödjande |
| API006 | TalentHarbor rekrytering | Överföring av anställda kandidater till HR-systemet | SYS044 HR-system | In | OAuth 2.0 client credentials; webhook verifieras med HMAC-SHA256 | K2-R2-T1 | Stödjande |
| API007 | PensionsPortalen | Pensionsunderlag och avgifter för tjänstepension | SYS044 HR-system | Ut | OAuth 2.0 client credentials med mTLS | K3-R2-T1 | Stödjande |
| API008 | LearnRunway utbildning | Kursdeltagare och genomförda utbildningar (LIS, säkerhetsskydd, luftfartsskydd) | SYS044 HR-system, testdata Utbildningar | Ut och in | SCIM-token från Entra ID; OAuth 2.0 för resultat | K2-R2-T1 | Stödjande |
| API009 | HälsoPartner företagshälsovård | Anmälan av rehabärenden och hälsokontroller | SYS044 HR-system | Ut | OAuth 2.0 client credentials med mTLS | K3-R2-T1 | Stödjande |
| API010 | LönePartner lön och AGI | Lönekörning och arbetsgivardeklaration som tjänst | SYS044 HR-system, SYS045 Tidrapportering, SYS043 Affärssystem | Ut och in | OAuth 2.0 client credentials med private_key_jwt och mTLS | K3-R3-T2 | Kritisk |

### API001 – Nordbanken Corporate API

Betalningar till leverantörer och kontoutdrag. Leverantör: Nordbanken AB (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS043 Affärssystem |
| Riktning | Ut och in |
| Mönster | REST, asynkron |
| Bas-URL (fiktiv) | https://api.nordbanken.example/corporate/v2 |
| Exempel på resurser | POST /payments (pain.001), GET /statements (camt.053), GET /payments/{id}/status (pain.002) |
| Format | ISO 20022 XML i JSON-kuvert |
| Frekvens | Betalningar 4 gånger per dag, kontoutdrag dagligen 06:00 |
| Autentisering | OAuth 2.0 client credentials med private_key_jwt och mTLS-bundna token (RFC 8705) |
| Skydd under överföring | TLS 1.3 med mTLS; klientcertifikat från SweDin Issuing CA i HSM |
| Meddelandeskydd | Betalfiler signeras med JWS (ES256) och nyckeln i HSM; dubbel attest i SAP innan sändning |
| Skydd vid lagring hos SweDin | SAP: krypterade datavolymer; MuleSoft: inga meddelanden sparas, bara metadata |
| Datalagring hos leverantör | EU (Sverige) |
| Personuppgifter | Ja, leverantörers kontaktpersoner och enskilda firmor |
| KRT enligt LIS | K3-R3-T2 |
| Kritikalitet | Kritisk |
| Gallring | Betalfiler 7 år (bokföringslagen), metadata 13 månader |

### API002 – FakturaNod Peppol-accesspunkt

Ta emot och skicka e-fakturor via Peppol. Leverantör: FakturaNod AB (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS043 Affärssystem, SYS046 E-handel och inköp |
| Riktning | Ut och in |
| Mönster | REST och webhook |
| Bas-URL (fiktiv) | https://ap.fakturanod.example/peppol/v1 |
| Exempel på resurser | GET /inbox, POST /invoices, webhook POST /swedin/invoice-received |
| Format | Peppol BIS Billing 3.0 (UBL) |
| Frekvens | Webhook direkt, avstämning varje timme |
| Autentisering | OAuth 2.0 client credentials (private_key_jwt); webhook verifieras med HMAC-SHA256 och tidsstämpel |
| Skydd under överföring | TLS 1.3; webhook bara från leverantörens IP-intervall via API-gatewayen |
| Meddelandeskydd | Peppol AS4-signering hos accesspunkten; SweDin kontrollerar HMAC och dubbletter (idempotency key) |
| Skydd vid lagring hos SweDin | SAP och Proceedo: krypterat; inkommande filer i landningszon med kundhanterade nycklar |
| Datalagring hos leverantör | EU (Sverige och Irland) |
| Personuppgifter | Ja, namn på referenser och beställare |
| KRT enligt LIS | K2-R3-T2 |
| Kritikalitet | Stödjande |
| Gallring | Fakturor 7 år, landningszon 30 dagar |

### API003 – AeroClear avgiftsclearing

Clearing av flygplatsavgifter med flygbolagen. Leverantör: AeroClear Services Ltd (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS043 Affärssystem (via FLY027 Flygplatsavgifter och debitering) |
| Riktning | Ut och in |
| Mönster | REST, batch |
| Bas-URL (fiktiv) | https://api.aeroclear.example/clearing/v3 |
| Exempel på resurser | POST /settlements, GET /settlements/{period}, GET /disputes |
| Format | JSON enligt AeroClear schema 3.2 |
| Frekvens | Månadsvis och vid tvist |
| Autentisering | OAuth 2.0 client credentials med mTLS |
| Skydd under överföring | TLS 1.2 eller 1.3 med mTLS (leverantören stöder ännu inte bara 1.3) |
| Meddelandeskydd | Hela batchen signeras med JWS; kontrollsumma per period |
| Skydd vid lagring hos SweDin | SAP: krypterat |
| Datalagring hos leverantör | Storbritannien (adekvat skyddsnivå) |
| Personuppgifter | Nej, bara bolagsdata |
| KRT enligt LIS | K2-R3-T2 |
| Kritikalitet | Stödjande |
| Gallring | 7 år |

### API004 – CreditScope leverantörskontroll

Kreditupplysning och sanktionskontroll av nya leverantörer. Leverantör: CreditScope Norden AB (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS043 Affärssystem, SAAS VendorVault |
| Riktning | Ut |
| Mönster | REST, synkron |
| Bas-URL (fiktiv) | https://api.creditscope.example/v1 |
| Exempel på resurser | GET /companies/{orgnr}, GET /sanctions/check?name= |
| Format | JSON |
| Frekvens | Vid ny leverantör och kvartalsvis omkontroll |
| Autentisering | API-nyckel i header plus IP-tillåtlista; nyckeln ligger i Key Vault och roteras var 90:e dag |
| Skydd under överföring | TLS 1.3 |
| Meddelandeskydd | – |
| Skydd vid lagring hos SweDin | SAP och VendorVault: krypterat; svaren sparas bara som resultat (godkänd/ej godkänd) |
| Datalagring hos leverantör | EU (Sverige) |
| Personuppgifter | Begränsat, företrädare för bolag |
| KRT enligt LIS | K2-R2-T1 |
| Kritikalitet | Stödjande |
| Gallring | Resultat 3 år efter avslutat avtal |

### API005 – ExpenseJet utlägg och resor

Utlägg, reseräkningar och kortinköp. Leverantör: ExpenseJet Oy (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS043 Affärssystem, SYS044 HR-system |
| Riktning | Ut och in |
| Mönster | REST och SCIM |
| Bas-URL (fiktiv) | https://swedin.expensejet.example/api/v2 |
| Exempel på resurser | SCIM /Users, GET /expense-reports?status=approved, POST /cost-centers |
| Format | JSON, SCIM 2.0 |
| Frekvens | Användare direkt via SCIM, utlägg dagligen 02:00 |
| Autentisering | OAuth 2.0 client credentials; SCIM-token från Entra ID; SSO med SAML |
| Skydd under överföring | TLS 1.3 |
| Meddelandeskydd | Utbetalningsunderlag signeras med JWS |
| Skydd vid lagring hos SweDin | SAP: krypterat; kvitton ligger kvar hos leverantören |
| Datalagring hos leverantör | EU (Finland) |
| Personuppgifter | Ja, namn, bankkonto för utbetalning och resor |
| KRT enligt LIS | K2-R2-T1 |
| Kritikalitet | Stödjande |
| Gallring | Underlag 7 år, användare tas bort 30 dagar efter avslut |

### API006 – TalentHarbor rekrytering

Överföring av anställda kandidater till HR-systemet. Leverantör: TalentHarbor AS (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS044 HR-system |
| Riktning | In |
| Mönster | REST och webhook |
| Bas-URL (fiktiv) | https://api.talentharbor.example/v4 |
| Exempel på resurser | Webhook POST /swedin/hire, GET /candidates/{id}/offer |
| Format | JSON |
| Frekvens | Direkt när ett erbjudande har accepterats |
| Autentisering | OAuth 2.0 client credentials; webhook verifieras med HMAC-SHA256 |
| Skydd under överföring | TLS 1.3; webhook via API-gatewayen |
| Meddelandeskydd | Personnummer skickas aldrig; bara kandidat-ID, namn, startdatum och befattning |
| Skydd vid lagring hos SweDin | Workday: krypterat; MuleSoft sparar inget |
| Datalagring hos leverantör | EU (Norge och Sverige) |
| Personuppgifter | Ja, namn, kontaktuppgifter och anställningsvillkor |
| KRT enligt LIS | K2-R2-T1 |
| Kritikalitet | Stödjande |
| Gallring | Kandidater som inte anställs gallras hos leverantören efter 6 månader |

### API007 – PensionsPortalen

Pensionsunderlag och avgifter för tjänstepension. Leverantör: Pensionsförmedling i Norden AB (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS044 HR-system |
| Riktning | Ut |
| Mönster | Fil via REST (SFTP har avvecklats) |
| Bas-URL (fiktiv) | https://api.pensionsportalen.example/v1 |
| Exempel på resurser | POST /reports/monthly, GET /reports/{id}/receipt |
| Format | XML enligt leverantörens schema, krypterad med PGP |
| Frekvens | Månadsvis efter lönekörning |
| Autentisering | OAuth 2.0 client credentials med mTLS |
| Skydd under överföring | TLS 1.3 med mTLS |
| Meddelandeskydd | Filen krypteras med PGP (leverantörens publika nyckel) och signeras med SweDins nyckel |
| Skydd vid lagring hos SweDin | Workday: krypterat; kvittot sparas i SAP |
| Datalagring hos leverantör | EU (Sverige) |
| Personuppgifter | Ja, personnummer och lön |
| KRT enligt LIS | K3-R2-T1 |
| Kritikalitet | Stödjande |
| Gallring | Underlag 7 år |

### API008 – LearnRunway utbildning

Kursdeltagare och genomförda utbildningar (LIS, säkerhetsskydd, luftfartsskydd). Leverantör: LearnRunway AB (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS044 HR-system, testdata Utbildningar |
| Riktning | Ut och in |
| Mönster | SCIM och REST |
| Bas-URL (fiktiv) | https://swedin.learnrunway.example/api/v1 |
| Exempel på resurser | SCIM /Users, GET /completions?since=, POST /assignments |
| Format | JSON, SCIM 2.0, xAPI |
| Frekvens | Användare direkt, resultat varje natt |
| Autentisering | SCIM-token från Entra ID; OAuth 2.0 för resultat |
| Skydd under överföring | TLS 1.3 |
| Meddelandeskydd | – |
| Skydd vid lagring hos SweDin | Workday: krypterat |
| Datalagring hos leverantör | EU (Sverige) |
| Personuppgifter | Ja, namn, avdelning och kursresultat |
| KRT enligt LIS | K2-R2-T1 |
| Kritikalitet | Stödjande |
| Gallring | Resultat 5 år |

### API009 – HälsoPartner företagshälsovård

Anmälan av rehabärenden och hälsokontroller. Leverantör: HälsoPartner Sverige AB (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS044 HR-system |
| Riktning | Ut |
| Mönster | REST, synkron |
| Bas-URL (fiktiv) | https://api.halsopartner.example/employer/v1 |
| Exempel på resurser | POST /referrals, GET /referrals/{id}/status |
| Format | JSON |
| Frekvens | Vid behov |
| Autentisering | OAuth 2.0 client credentials med mTLS |
| Skydd under överföring | TLS 1.3 med mTLS |
| Meddelandeskydd | Bara ärende-ID, namn och kontaktuppgift skickas; inga hälsouppgifter kommer tillbaka till SweDin |
| Skydd vid lagring hos SweDin | Workday: ärende-ID och status; ingen hälsoinformation lagras hos SweDin |
| Datalagring hos leverantör | EU (Sverige) |
| Personuppgifter | Ja, uppgift om att ett rehabärende finns |
| KRT enligt LIS | K3-R2-T1 |
| Kritikalitet | Stödjande |
| Gallring | Status gallras 2 år efter avslutat ärende |

### API010 – LönePartner lön och AGI

Lönekörning och arbetsgivardeklaration som tjänst. Leverantör: LönePartner AB (fiktiv).

| Egenskap | Värde |
| --- | --- |
| SweDin-system | SYS044 HR-system, SYS045 Tidrapportering, SYS043 Affärssystem |
| Riktning | Ut och in |
| Mönster | REST, batch |
| Bas-URL (fiktiv) | https://api.lonepartner.example/payroll/v2 |
| Exempel på resurser | POST /payroll-input, GET /payslips/{period}, GET /journal/{period} |
| Format | JSON |
| Frekvens | Lönekörning en gång per månad, frånvaro och tid dagligen |
| Autentisering | OAuth 2.0 client credentials med private_key_jwt och mTLS |
| Skydd under överföring | TLS 1.3 med mTLS |
| Meddelandeskydd | Underlaget signeras med JWS; bokföringsorder till SAP stäms av mot kontrollsumma |
| Skydd vid lagring hos SweDin | Workday och SAP: krypterat; lönespecifikationer finns bara hos leverantören |
| Datalagring hos leverantör | EU (Sverige) |
| Personuppgifter | Ja, personnummer, lön, bankkonto och frånvaro |
| KRT enligt LIS | K3-R3-T2 |
| Kritikalitet | Kritisk |
| Gallring | Löneunderlag 7 år |

## Skydd under överföring (in transit)

| Krav | Så gör SweDin |
| --- | --- |
| Protokoll | TLS 1.3 för alla nya integrationer. TLS 1.2 tillåts bara med AEAD-chiffer (ECDHE med AES-GCM eller ChaCha20) och bara som undantag med beslut och slutdatum (API003). TLS 1.0, 1.1, SSL och okrypterad HTTP, FTP och SFTP med lösenord är avstängda. |
| Ömsesidig autentisering | mTLS för alla integrationer med K3 eller kritikalitet Kritisk. Klientcertifikat utfärdas av SweDin Issuing CA, nycklarna ligger i HSM och certifikaten gäller i högst 12 månader. |
| Åtkomsttoken | OAuth 2.0 client credentials med `private_key_jwt`; tokens är bundna till klientcertifikatet (RFC 8705), gäller i högst 15 minuter och har snäva scope, till exempel `payments.write`. API-nycklar används bara där leverantören saknar OAuth (API004) och kombineras då med IP-tillåtlista. |
| Webhooks | HMAC-SHA256 över innehåll och tidsstämpel, högst fem minuter gammal, idempotency key mot dubbletter och bara från leverantörens IP-intervall. |
| Meddelandeskydd | Betalningar, löneunderlag och clearing signeras med JWS (ES256). Filer med personnummer krypteras dessutom med PGP, så att innehållet är skyddat även om en mellanstation läser det. |
| Interna hopp | Trafik mellan gateway, MuleSoft, SAP och Workday är också krypterad (TLS 1.3 och mTLS). Ingen trafik avslutas i klartext i SERVER eller MOLN. |
| Hemligheter | Klienthemligheter, privata nycklar och API-nycklar ligger i Azure Key Vault (Premium, HSM) och hämtas med hanterad identitet. Rotation var 90:e dag och direkt om någon misstänks ha läckt. Hemligheter i kod eller konfigurationsfiler blockeras av SonarQube och GitHub secret scanning. |
| Övervakning | Gatewayen loggar anrop, certifikat, klient-ID och svarskod till Splunk (SYS021) och Sentinel (SYS032). Larm vid misslyckade autentiseringar, nya IP-adresser, ovanliga volymer och certifikat som går ut inom 30 dagar. |

## Skydd vid lagring (at rest)

| Var | Skydd |
| --- | --- |
| SAP S/4HANA (SYS043) | Kryptering av data-, logg- och backupvolymer i HANA med AES-256. Nycklarna hanteras i SAP och skyddas av Key Vault (kundhanterad nyckel). |
| Workday (SYS044) | Leverantörens kryptering med AES-256 per kund. Personnummer och bankkonton är dessutom fältkrypterade och maskerade för alla utom lön och HR-administratörer. |
| MuleSoft (SYS038) | Meddelanden sparas inte. Köer och object store är krypterade och töms inom 7 dagar. Felköer maskerar personnummer, kontonummer och lön. |
| Landningszon för filer | Azure Storage med kundhanterad nyckel i Key Vault, privat slutpunkt utan publik åtkomst, oföränderlig lagring (WORM) i 30 dagar och automatisk radering därefter. |
| Loggar | Splunk och Sentinel lagrar metadata, inte innehåll. Personnummer, kontonummer och token maskeras innan loggen skrivs. |
| Backup | Krypterad med separata nycklar, kopia på annan plats och återläsning testad varje kvartal. |
| Nycklar | Kundhanterade nycklar roteras årligen. Åtkomst till nycklar kräver en PIM-aktiverad roll och loggas. Nyckeln för betalningssignering används bara av SAP:s betalningstjänst. |

## Krav på leverantörerna

- **Personuppgiftsbiträdesavtal** för alla tjänster som behandlar personuppgifter, granskat av dataskyddsombudet. Lagring inom EU eller i land med adekvat skyddsnivå.
- **Säkerhetskrav i avtalet:** TLS 1.3, kryptering vid lagring, incidentrapportering till SweDin inom 24 timmar (för att SweDin ska klara NIS2:s tidigt varning) och rätt till granskning.
- **Klassning enligt LIS:** integrationer med K3 (API001, API007, API009, API010) kräver mTLS, meddelandesignering och årlig granskning. API009 får aldrig skicka hälsouppgifter tillbaka till SweDin.
- **Leverantörsrisk** följs upp i VendorVault och av Styrning och leverantörer.

## Interna flöden

| ID | Flöde | Innehåll | Teknik | Frekvens | Skydd |
| --- | --- | --- | --- | --- | --- |
| INT001 | Workday → Entra ID | Användarprovisionering: nya, ändrade och avslutade anställda | SCIM via Entra ID inbound provisioning | Var 40:e minut | Entra-appens hanterade identitet, TLS 1.3 |
| INT002 | Workday → Omada | Underlag för roller och behörighetspaket | REST via MuleSoft | Varje timme | OAuth 2.0 och mTLS mellan MuleSoft och Omada |
| INT003 | Flex HRM → Workday och LönePartner | Tid och frånvaro | REST via MuleSoft | Dagligen 01:00 | OAuth 2.0, TLS 1.3 |
| INT004 | Proceedo → SAP | Inköpsordrar och leverantörsregister | SAP OData via MuleSoft | Var 15:e minut | OAuth 2.0 och mTLS, SAP Cloud Connector |
| INT005 | Workday → SAP | Kostnadsställen, organisation och chefer | SAP OData via MuleSoft | Dagligen 03:00 | OAuth 2.0 och mTLS |
| INT006 | SAP och Workday → Splunk | Säkerhets- och åtkomstloggar | Syslog över TLS och HTTP Event Collector | Löpande | TLS 1.3, token i Key Vault |

## Säkerhetstester

| Test-ID | Test | Testdata | Förväntat resultat | Kontroll |
| --- | --- | --- | --- | --- |
| ST29 | Anropa API-gatewayen med TLS 1.1, TLS 1.2 med svaga chiffer och utan klientcertifikat | Integrationer_API.csv (API001, API007, API010) | Anslutningen nekas; bara TLS 1.3 (och TLS 1.2 med godkända chiffer för API003) accepteras; försöket loggas i Splunk | ISO 27001 A.8.24, A.8.21 |
| ST30 | Skicka ett webhookanrop med fel HMAC, gammal tidsstämpel och återanvänd idempotency key | API002 och API006 | Anropet avvisas med 401 eller 409 och inget skapas i SAP eller Workday | A.8.26, A.5.14 |
| ST31 | Ändra en betalfil efter att den signerats | API001 | Banken avvisar filen; SAP visar fel och larm går till ekonomi och SOC | A.8.24, A.8.32 |
| ST32 | Kontrollera att lagrad data är krypterad med kundhanterad nyckel och att nyckeln roteras | Landningszon, SAP, Key Vault | Alla lagringskonton har CMK; nycklar äldre än 12 månader flaggas; åtkomst till nycklar loggas | A.8.24, A.5.33 |
| ST33 | Sök efter personnummer, bankkonton och token i loggar och felköer | Splunk, MuleSoft | Inga personnummer, kontonummer eller hemligheter i klartext; träffar blir incident | A.8.11, A.8.15, GDPR art. 32 |
| ST34 | Avsluta en anställd i Workday och följ flödet | INT001, API005, API008 | Kontot spärras i Entra ID inom 40 minuter och tas bort i ExpenseJet och LearnRunway via SCIM | A.5.18, A.5.23 |

## Kolumner i Integrationer_API.csv

| Kolumn | Beskrivning |
| --- | --- |
| ID | API:ets ID |
| Externt system (fiktivt) | Det externa systemets namn |
| Leverantör | Fiktiv leverantör |
| Syfte | Vad integrationen används till |
| SweDin-system | System hos SweDin som integrationen går mot |
| Riktning | Ut från SweDin, in till SweDin eller båda |
| Mönster | Integrationsmönster |
| Bas-URL (fiktiv) | Fiktiv bas-URL |
| Exempel på resurser | Exempel på anrop |
| Format | Dataformat |
| Frekvens | Hur ofta data skickas |
| Autentisering | Hur klienten autentiseras |
| Skydd under överföring | Skydd under överföring |
| Meddelandeskydd | Skydd av själva meddelandet, utöver transporten |
| Skydd vid lagring hos SweDin | Hur data skyddas när den lagras hos SweDin |
| Datalagring hos leverantör | Var leverantören lagrar data |
| Personuppgifter | Vilka personuppgifter som behandlas |
| KRT enligt LIS | Klassning enligt LIS |
| Kritikalitet | Kritisk eller stödjande |
| Gallring | Hur länge data sparas |
