# SweDin Airports – testdata för nya system inom flyget

Det här projektet är **testdata för införande av nya system inom flyget**. Det beskriver ett påhittat flygplatsbolag, SweDin Airports, med organisation, personal, gäster, system, behörigheter, säkerhetsrutiner och kontaktuppgifter. Datan kan användas för att testa och demonstrera nya system, till exempel behörighetshantering, identitet och MFA, onboarding, systemregister och AI-agenter, utan att använda riktiga uppgifter. Onboardingagenten 007 är ett exempel på hur datan kan användas.

**Allt är påhittat**, se [Om datan](#om-datan--allt-är-fiktivt) nedan. Alla adresser, länkar och e-post använder den påhittade domänen `swedin.flyg`, som inte är en riktig toppdomän, så adresserna kan aldrig nå en verklig sida eller brevlåda.

## Om datan – allt är fiktivt

Allt innehåll i det här repositoryt är **påhittad testdata**:

- **Företaget och verksamheten:** SweDin Airports, flygplatserna i Edsbyn, Öregrund och Bohus och flygbolagen finns inte. Materialet beskriver inte någon verklig flygplatsoperatör eller myndighet.
- **Personer:** namn, titlar, e-postadresser, mobilnummer, badgenummer, anställningsdatum, säkerhetsklasser och registerkontroller är påhittade. Om något liknar en verklig person är det en slump. Mobilnumren är slumpade och kan råka tillhöra någon, så ring dem inte.
- **System och leverantörer:** systemregister, klassningar, behörigheter, ledtider, integrationer, API:er, nätverkszoner, IP-nät, NAC-regler och säkerhetstester är påhittade. Leverantörer med "(fiktiv)" i namnet finns inte, och domänerna `swedin.flyg`, `swedin.onmicro.flyg` och `*.example` går inte att nå.
- **Kända produktnamn:** produkter som Microsoft 365, Entra ID, Intune, SAP S/4HANA, Workday, ServiceNow, CyberArk, Omada, MuleSoft, Splunk och SITA nämns bara för att de är allmänt använda inom IT och flyg. Att en produkt nämns säger inget om vilka system någon verklig organisation använder, och beskrivningarna av hur de är konfigurerade är påhittade. Varumärkena tillhör sina respektive ägare.
- **Lagar och standarder** (säkerhetsskyddslagen, cybersäkerhetslagen/NIS2, dataskyddsförordningen, ISO/IEC 27001 och MCF:s metodstöd) är verkliga, men hur de tillämpas här är ett exempel och inte juridisk rådgivning.


## Exempel: onboardingagenten 007

**007** är en onboardingagent i Copilot Studio. Den hjälper nyanställda på IT från första dagen fram till *startbanan*, alltså tills de kan ta egna arbetsuppgifter. Den nyanställda väljer grupp och flygplats och får då:

- en checklista med behörigheter, sorterad så att det som har längst ledtid kommer först
- det som gäller på den egna flygplatsen
- uppgift om vem man kontaktar om ett system.

En chef kan också se vilka av sina nyanställda som har sena beställningar. Agenten delar inte ut behörigheter och frågar aldrig efter personnummer.

**Viktigaste lärdomen:** 007 kan inte korta säkerhetsprövningen, som tar 15–20 dagar för flygplatssystemen. Men den kan se till att beställningen görs dag 1 i stället för vecka 2. Agenten visar dessutom själv var dokumentationen saknas.

## Innehåll

| Fil | Vad den innehåller |
| --- | --- |
| `01_Agentbeskrivning_007.docx` | Beskrivning av agenten 007: vad som startar den, vilka källor den använder, vad den levererar och vilka kunskapsluckor som finns |
| `02_Organisation_och_system.xlsx` | Hela datamängden i en arbetsbok med 24 blad: personal, gäster, system, behörigheter, flygbolag, flygplatser, testdata, nätverkszoner, NAC och säkerhetstester. Varje område finns också som egen mapp med Markdown och CSV |
| `03_Systemdokumentation.docx` | Dokumentation enligt ISO/IEC 27001:2022 med klassning enligt LIS (K/R/T 0–3, enligt MSB:s metodstöd) för fem centrala system |
| `04_Befattningsbeskrivning_Servicedesktekniker.docx` | Roll- och befattningsbeskrivning, behörigheter och vägen till startbanan |
| `05_Cheatsheet_007_Copilot_Studio.docx` | Så bygger ni 007: fält, kunskapskällor, startfrågor, testpromptar och tips |
| `kunskapskallor_007/` | Färdiga filer att ladda upp i Copilot Studio, plus instruktionstexten i `007_instruktioner.txt` |
| `organisation/` | IT-avdelningens 80 medarbetare med organisation, chefer och sammanställning av licenser, säkerhetsklass och distansarbete |
| `systemregister/` | De 59 IT-systemen med zon, ägare, systemförvaltare och klassning enligt LIS, samt behörighet per roll |
| `flygplatser/` | De tre flygplatserna och de tre fiktiva flygbolagen |
| `roller/` | 115 fiktiva rollbeskrivningar, en md per roll (68 på IT och 47 i verksamheten), med uppgifter, kompetens, behörighetspaket, system och behörighetsroller, IT-verktyg, NAC-nivå, zoner, fysisk åtkomst och säkerhetsskydd, samt `Rollkatalog.csv` |
| `flygsystem/` | 30 påhittade system för flygplatsdriften med behörighetsroller, klassning enligt LIS och beställningslänkar, samt behörighet per roll. Finns som Markdown och CSV |
| `behorighetspaket/` | 36 påhittade behörighetspaket (grund, roll, flygplats och tillägg) kopplade till system och roller, med attestregler och beställningslänkar |
| `nyanstallda/` | 60 påhittade nyanställda med roll, chef, placering, startdatum, paket att beställa och status. Används av 007 för att slå upp nyanställda och chefernas listor |
| `externa_appar/` | 15 påhittade externa applikationer, till exempel leverantörs-, flygbolags- och myndighetsportaler, som alltid kräver MFA |
| `mfa/` | Fiktiv rutin för MFA-onboarding: tillfällig kod dag 1, Authenticator, nyckel (passkey), FIDO2 och vad man gör vid förlorad telefon |
| `vpn/` | Fiktiv rutin för distansarbete: vem som får arbeta hemifrån, VPN-profilerna Kontor och Admin, beställning, första anslutningen och felsökning |
| `sakerhetsprovning/` | Säkerhetsklasser, statusar för registerkontroll och vad chef och nyanställd gör när prövningen inte är klar, med hänvisning till säkerhetsskyddslagen |
| `kontakter/` | Kontaktkatalog med e-post (förnamn.efternamn@swedin.flyg) och fiktiva mobilnummer för IT:s 80 medarbetare och 60 nyanställda, personalen i verksamheten och en lista över chefer |
| `gaster/` | 40 fiktiva gäster (konsulter, leverantörer, flygbolag och revisorer) med bolag, roll, e-post, mobil, mobiltyp, MFA, värd, gästpaket och giltighetstid. Finns också som bladen Gäster och Gästpaket i Excelfilen |
| `verksamhet/` | 176 fiktiva medarbetare utanför IT-avdelningen (säkerhetskontroll, räddning, terminal, ramp, teknik, flygplatssystem, digitalisering med flera), varav 76 flyttade från IT, med samma kolumner som IT-personalen; 10 har en adminroll i ett verksamhetssystem |
| `saas/` | 5 fiktiva SaaS-tjänster (QueueCast, CrewSync, AeroForms, TerminalChat, VendorVault) med SSO, SCIM, licenser, kostnad, datalagring, verksamhetsägare och systemförvaltare |
| `testdata/` | Utökad testdata: Entra-export med 44 avsiktliga fel och facit, avslut och rollbyten, enheter, grupper och villkorlig åtkomst, utbildningar och ServiceNow-ärenden |
| `testdata/Test-tenant.md` | Guide för att läsa in och använda testdatan i en separat test-tenant för Entra ID och Microsoft 365 |
| `Uppdragslogg.md` | Logg över alla uppgifter och ändringar i projektet |
| `arkitektur/` | Sex fiktiva arkitekturskisser över systemlandskap, integrationer, identitet, flygplatsdrift, beroenden och nätverkszoner, som PDF och Visio (.vsdx) |
| `integrationer/` | Tio fiktiva API:er mot externa tjänster (bank, e-faktura, clearing, lön, pension, rekrytering, utbildning med flera) som integrerar med affärssystemet och HR-systemet, med krav på skydd under överföring och vid lagring |
| `sakerhet/` | Nätverkszoner (DMZ, CLIENT, OP, OT, IOT, MOBIL med flera) och vilka system som ligger var, flödesmatris, det fiktiva NAC-systemet PortWarden med åtkomstnivåer 0–5 och 118 nätverksenheter, samt 28 förslag på säkerhetstester och en mall för att klassa applikationer enligt LIS, säkerhetsskyddslagen och NIS2 |
| `lankar/` | Fiktiva länkar och kontaktvägar: Omada, ServiceNow, intranät, e-post, funktionsbrevlådor och Teams-kanaler |
| `markdown/` | Samma dokument som Markdown, för den som vill redigera i text |

## Bygg 007 i Copilot Studio på 10 minuter

1. Skapa en ny agent och ge den namnet **007**.
2. Klistra in `kunskapskallor_007/007_instruktioner.txt` i fältet **Instructions**.
3. Ladda upp alla arton kunskapskällor i `kunskapskallor_007` under **Knowledge** (allt utom instruktionstexten). Ge varje källa en beskrivning enligt cheatsheetet.
4. Lägg in startfrågorna från cheatsheetet.
5. Kör testpromptarna och gränstesterna innan agenten tas i bruk.


## SweDin Airports

Huvudkontoret ligger i Edsbyn, och bolaget driver tre flygplatser. Alla systemägare och systemförvaltare sitter på huvudkontoret.

| Flygplats | Trafik | IT på plats |
| --- | --- | --- |
| Edsbyn (huvudkontor) | Dygnet runt, med charter | Servicedesk och driftcentral dygnet runt |
| Öregrund | 06–22 | 2 fälttekniker dagtid |
| Bohus | 05.30–23 | 3 fälttekniker dagtid |

| Flygbolag | Bas | Utrikes |
| --- | --- | --- |
| Hälsinge Air | Edsbyn | Oslo, Helsingfors, Köpenhamn |
| Skärgårdsvingar | Öregrund | Mariehamn, Åbo, Tallinn, Riga |
| Nordstjärnan Charter | Edsbyn | Gran Canaria, Antalya, Chania, Hurghada, Alicante, Málaga, Phuket (vinter) |

## IT-avdelningen (80 personer)

- **IT-chef (CIO)**
- **Stab:** IT-säkerhet, Arkitektur, Cybersäkerhet, Dataskydd (dataskyddsombud och två biträdande dataskyddsombud)
- **Användarservice:** Servicedesk (1st line), Klient och arbetsplats, Mobila enheter
- **Infrastruktur och drift:** Nätverk och kommunikation; Server, lagring och moln; Identitet och behörighet
- **IT-servicestyrning:** Incident och problem, Ändring och CAB, Release, CMDB och konfiguration

Flygplatssystem, verksamhetssystem, driftcentralen, teknisk support i terminal och styrning och leverantörer ligger i verksamheten, se `verksamhet/`.

## Licenser

| Licens | Antal | Vilka |
| --- | --- | --- |
| Microsoft 365 E5 | 248 | All IT-personal, inklusive nyanställda, och alla som flyttats från IT (216), chefer, verksamhetsadministratörer, ledningscentralen och säkerhetsenheten |
| Microsoft 365 F3 | 68 | Övrig personal i verksamheten, till exempel säkerhetskontrollanter, brandmän, rampagenter och kundvärdar |
| Microsoft Entra ID P1 | 23 | Sys-adm-kontona (fornamn.efternamn@swedin.onmicro.flyg) |

Licenserna finns i kolumnerna *Licens* och *Licens adm-konto*. Gäster har inga egna licenser.

## Kända luckor

- Det finns rollbeskrivningar för alla roller i `roller/`, men bara en utförlig befattningsbeskrivning med startbana, för servicedesk.
- Verksamheten saknar behörighetspaket i Omada, och verksamhetsadministratörerna saknar separata adminkonton.
- Rollprofiler i IGA saknas för 6 av 23 grupper.
- Säkerhetsprövning tar 15–20 dagar för flygplatssystemen. 9 av de 30 flygsystemen kräver den.
- Passerkort beställs utanför IGA, och processen skiljer sig mellan flygplatserna.
- Ärendehistoriken innehåller personuppgifter i fritext och kan inte användas som källa ännu.

## Licens

Materialet är licensierat under [Creative Commons Erkännande-IckeKommersiell 4.0 Internationell (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.sv). Du får dela och bearbeta det om du anger upphovet och inte använder det kommersiellt. Se `LICENSE`.
