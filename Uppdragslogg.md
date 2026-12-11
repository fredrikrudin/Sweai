# Uppdragslogg – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](README.md#om-datan--allt-är-fiktivt).

Sammanställning av uppgifterna jag har fått i den här konversationen och vad jag har gjort, i tidsordning. Allt material är fiktivt. Det mesta finns i GitHub-repot [fredrikrudin/Sweai](https://github.com/fredrikrudin/Sweai).

## 8 december 2026 – användningsfall och grundmaterial

| # | Uppgift | Vad jag gjorde |
| --- | --- | --- |
| 1 | Förklara en modell för att designa AI-agenter | Förklarade modellens fyra delar: trigger, ämneskunskap, nytta och kunskapsluckor |
| 2 | Ta fram ett användningsfall för en AI-agent | Föreslog fyra användningsfall. Efter era ramar (IT, inga personuppgifter, onboarding fram till riktiga arbetsuppgifter) blev det en onboardingagent, med en ifylld agentbeskrivning |
| 3 | Fiktivt organisationsschema för IT på en flygplats | Ritade ett schema med IT-chef, stab och fem enheter med 23 grupper |
| 4 | 150 fiktiva namn med etnisk spridning | Skapade ett kalkylark (Claude Sheets) med 150 medarbetare, chefer och ID |
| 5 | Systemregister med 59 system, behörigheter och roller | Lade till flikarna Systemregister och Behörighet per roll i kalkylarket |
| 6 | Systemdokumentation enligt ISO 27001 med klassning enligt MSB | Skapade ett dokument med klassning (K/R/T 0–3), fem systembeskrivningar och koppling till Annex A, och lade till KRT-kolumner för alla 59 system |
| 7 | Kalla klassningsmodellen LIS | Bytte namn till LIS i hela dokumentet |
| 8 | Roll- och befattningsbeskrivning | Skapade en befattningsbeskrivning för servicedesktekniker med behörigheter, LIS och vägen till startbanan |
| 9 | Bolaget heter SweDin Airports med flygplatser i Öregrund, Bohus och Edsbyn (huvudkontor, charter dygnet runt) samt tre flygbolag | Hittade på Hälsinge Air, Skärgårdsvingar och Nordstjärnan Charter och lade in dem i kalkylarket |
| 10 | Byt namn till SweDin Airports | Uppdaterade dokumenten |
| 11 | Cheatsheet för att bygga agenten i Copilot Studio | Skapade ett cheatsheet med instruktioner, kunskapskällor, startfrågor och testpromptar |
| 12 | Enkel onboarding för alla roller på alla tre flygplatserna, där systemägarna sitter på huvudkontoret | Förenklade prompten och lade till kunskapskällan Flygplatser |
| 13 | Var kommer namnet Taxi från? | Förklarade metaforen: taxningen från gaten till startbanan |
| 14 | Kalla agenten 007 | Bytte namn överallt |
| 15 | Samla allt i en zip med README | Byggde en zip med Word, Excel, Markdown och README |
| 16 | Pusha till GitHub-repot Sweai | Gjorde den första commiten till fredrikrudin/Sweai |
| 17 | 30 flygsystem med behörigheter och fiktiva länkar till bland annat e-post och Omada | Lade till `flygsystem/` och `lankar/` med domänen swedin.example |
| 18 | Behörighetspaket kopplade till system och roller | Lade till `behorighetspaket/` med 34 paket: grund, roll, flygplats och tillägg |
| 19 | 60 nyanställda kopplade till roller och chefer | Lade till `nyanstallda/` med paket, sista beställningsdag, status och flaggor |
| 20 | Allt är fiktivt, så koppla in det | Lade till Nyanställda och Medarbetare som kunskapskällor till 007. Agenten kan nu slå upp personer och visa chefens lista |
| 21 | Externa appar med MFA och en instruktion för MFA-onboarding | Lade till `externa_appar/` (15 appar) och `mfa/` |
| 22 | Distansarbete och VPN | Lade till `vpn/`, kolumner för distansarbete och VPN-profil samt paketen PKG-T-VPN och PKG-T-VPN-ADMIN |
| 23 | Säkerhetsklass och registerkontroll med instruktion | Lade till kolumner och `sakerhetsprovning/` med hänvisning till säkerhetsskyddslagen |
| 24 | E-post förnamn.efternamn@swedin.se för alla | Lade till e-postkatalogen i `kontakter/` och varnade för att domänen kan finnas på riktigt |
| 25 | Använd domänen swedin.flyg | Bytte alla adresser och länkar till swedin.flyg |

## 10 december 2026 – utökning till testdata

| # | Uppgift | Vad jag gjorde |
| --- | --- | --- |
| 26 | E-post och fiktivt mobilnummer för alla i Excel | Gav alla mobilnummer i formatet 079-xxxxxxx och skapade `Kontaktkatalog.xlsx` |
| 27 | Kolumner för MFA och mobiltyp (80 % iOS, 20 % Android) | Satte MFA-metod efter roll och slumpade mobiltyp |
| 28 | Nytt blad för gäster med bolag, roll, namn och MFA | Lade till `gaster/` med 40 gäster från 14 bolag och fyra gästpaket |
| 29 | Kolumnerna Registerkontrollerad, Säkerhetskontrollerad och Badgenummer (EAN) | Slumpade ja/nej och skapade unika EAN-13 med prefix 29, som är reserverat för internt bruk |
| 30 | Låt kolumnerna följa status | Kopplade ja/nej till statusen för registerkontroll |
| 31 | Datumkolumner med datum från de senaste 20 åren vid "ja" | Lade till datum för registerkontroll och säkerhetskontroll |
| 32 | Sys-adm-konto för cirka 10 % av IT | Gav 21 av 210 ett sys-adm-konto, främst i administrativa roller |
| 33 | Adresser fornamn.efternamn@swedin.onmicro.flyg | Lade till kolumnen Sys-adm-adress |
| 34 | 100 anställda utanför IT, varav cirka 10 med adminroll | Lade till `verksamhet/` med 13 avdelningar och 10 verksamhetsadministratörer |
| 35 | 5 fiktiva SaaS-tjänster | Lade till `saas/` med QueueCast, CrewSync, AeroForms, TerminalChat och VendorVault |
| 36 | Beskriv projektet som testdata för nya system inom flyget | Skrev om README och gjorde om agentbeskrivningen |
| 37 | Licenser: E5 för högre behörighet, F3 för lägre och P1 på adm-konton, plus förslag | Lade till licenskolumner (242 E5, 68 F3, 21 P1) och föreslog sju tillägg |
| 38 | Gör alla sju tilläggen | Lade till `testdata/`: Entra-export med 44 avsiktliga fel och facit, avslut och rollbyten, enheter, grupper och villkorlig åtkomst, utbildningar, ServiceNow-ärenden samt kostnadsställe och anställningsform |
| 39 | Summera uppgifterna i en md | Den här filen |
| 40 | Tester av IT-säkerhet, vilka system som finns i vilken zon och ett fiktivt NAC-system | Lade till `sakerhet/` med tolv zoner, flödesmatris, PortWarden NAC med nivå 0–5 (nivå 5: compliant enhet, användar- och datorcertifikat, 802.1X och MFA/YubiKey), 118 nätverksenheter och 28 säkerhetstester; Zon-kolumn på alla system |
| 41 | Mall med matris för klassning enligt LIS, säkerhetsskyddslagen och NIS2 | Lade till `Mall_klassning_LIS_SSL_NIS2.xlsx` och `.md` med beskrivning, listor, formler och exempel |
| 42 | Kontrollera att det finns aktuell md för varje område, dataset och funktion | Lade till README i `organisation/`, `systemregister/`, `flygplatser/` och `kunskapskallor_007/`, uppdaterade tabellerna med alla kolumner och en kolumnbeskrivning för varje CSV |
| 43 | Lägg till licens | Lade till `LICENSE` med CC BY-NC 4.0 |
| 44 | Fiktiva rollbeskrivningar, en md per roll, med behov av behörighet, IT-verktyg och åtkomst | Lade till `roller/` med 115 rollbeskrivningar och `Rollkatalog.csv`, genererade från datan i repot |
| 45 | En grupp för cybersäkerhet med 3 personer | Lade till gruppen Cybersäkerhet i staben (teamledare, cybersäkerhetsspecialist och OT-säkerhetsspecialist) med rollpaketet PKG-R-CYB, konton, enheter och utbildningar |
| 46 | Dataskyddsombud och 2 biträden inom IT | Lade till gruppen Dataskydd i staben med rollpaketet PKG-R-DPO |
| 47 | Minska IT till 80 personer och flytta övriga till verksamheten | Flyttade 76 personer: enheterna Flygplatssystem och Verksamhetssystem, Driftcentral 24/7, Teknisk support i terminal, Styrning och leverantörer och en arkitekt. Verksamheten har nu 176 personer och kolumnerna Grupp och Sys-adm-adress |
| 48 | Fiktiva API:er för externa system som integrerar mot affärssystem och HR-system, med säker trafik under överföring och vid lagring | Lade till `integrationer/` med tio API:er, sex interna flöden, krav på TLS 1.3, mTLS, OAuth 2.0, signering och kryptering med kundhanterade nycklar, samt säkerhetstesterna ST29–ST34 |
| 49 | Förtydliga överallt att data och system är fiktiva och att kända produktnamn bara används för att de är allmänt använda | Lade till avsnittet Om datan i README, en notis överst i alla md- och Word-filer, bladet Om datan i alla Excelfiler och en rad i 007:s instruktioner |
| 50 | Fiktiva arkitekturskisser över system, integrationer och beroenden, som Visio eller PDF | Lade till `arkitektur/` med sex skisser som PDF och SVG. Visio-filen gick inte att öppna i Visio och togs bort tills vidare |

## Var materialet finns

| Plats | Innehåll |
| --- | --- |
| GitHub: fredrikrudin/Sweai | Allt aktuellt material i Markdown, CSV, Excel och Word, inklusive kunskapskällor till 007 |
| Claude Sheets: Fiktiv IT-avdelning – 150 medarbetare | Första versionen av medarbetare, systemregister, behörighet per roll och flygbolag. Har inte följt med senare ändringar |
| Claude Docs: Systemdokumentation, Befattningsbeskrivning och Cheatsheet | Första versionerna. De har inte följt med ändringarna i GitHub |

## Använda testdatan i en test-tenant

Testdatan är gjord för att läsas in i en separat test-tenant i Entra ID och Microsoft 365. Läs aldrig in den i produktionsmiljön.

### 1. Skaffa en test-tenant

| Alternativ | Passar för | Att tänka på |
| --- | --- | --- |
| Microsoft 365 Developer Program (E5-sandlåda) | Tester av Entra ID, Intune, villkorlig åtkomst och Copilot Studio | Ger 25 E5-licenser. Bara den som uppfyller kraven får en sandlåda, till exempel prenumeranter på Visual Studio Professional eller Enterprise ([Microsoft Learn, FAQ](https://learn.microsoft.com/sv-se/office/developer-program/office-365-developer-program-faq)) |
| Egen testtenant med provlicenser | Längre tester och flera administratörer | Skapa en ny tenant och aktivera provversioner av E5, F3 och Entra ID P1 |
| Organisationens befintliga testtenant | Tester nära produktionsuppsättningen | Kontrollera att den är helt skild från produktion och att testdatan får läsas in där |

### 2. Anpassa datan till tenanten

- **Domänen:** `swedin.flyg` och `swedin.onmicro.flyg` kan inte verifieras, eftersom `.flyg` inte är en riktig toppdomän. Byt suffixet mot tenantens egen domän, till exempel `fornamn.efternamn@swedintest.onmicrosoft.com`.
- **Licenser:** En sandlåda har bara 25 E5-licenser. Skapa alla 310 konton olicensierade och licensiera ett urval, till exempel en grupp, en chef och några nyanställda.
- **Mobilnummer:** Lägg inte in mobilnumren i fältet `mobilePhone` eller som MFA-metod. De är slumpade och kan tillhöra verkliga personer.
- **Gäster:** Gästernas adresser på `.example` kan inte ta emot e-post. Bjud in dem utan att skicka inbjudan.
- **Märkning:** Sätt till exempel `companyName = "SweDin Testdata"` på alla konton, så att de är lätta att hitta och ta bort.

### 3. Läs in användare med Microsoft Graph PowerShell

`testdata/Entra_konton.csv` innehåller alla konton, inklusive de avsiktliga felen. Läs in den om ni vill testa hur ett system hittar felen. Använd i stället `kontakter/E-postkatalog.csv` och `verksamhet/Verksamhet.csv` om ni vill ha en ren tenant.

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All","Group.ReadWrite.All","Directory.ReadWrite.All"
$tenant = "swedintest.onmicrosoft.com"
$rader  = Import-Csv .\testdata\Entra_konton.csv -Delimiter ';' -Encoding UTF8 |
          Where-Object { $_.Kontotyp -in 'Medlem','Sys-adm-konto','Tjänstekonto' }

foreach ($r in $rader) {
    $upn = ($r.UPN -split '@')[0] + "@$tenant"
    New-MgUser -UserPrincipalName $upn -DisplayName $r.Visningsnamn `
        -MailNickname ($upn -split '@')[0] -AccountEnabled:($r.Status -eq 'Aktiverat') `
        -EmployeeId $r.'Anställnings-ID' -Department $r.'Avdelning/grupp' `
        -CompanyName "SweDin Testdata" -UsageLocation "SE" `
        -PasswordProfile @{ Password = [guid]::NewGuid().ToString() + "Aa1!"; ForceChangePasswordNextSignIn = $true }
}
```

Chefer sätts i en andra körning, när alla konton finns, med `Set-MgUserManagerByRef`. Titel, placering och anställningsform finns i personlistorna och kan läggas till på samma sätt.

### 4. Grupper, licenser och villkorlig åtkomst

- **Grupper:** Skapa grupperna i `testdata/Grupper.csv`. Dynamiska grupper skapas med regeln i kolumnen *Regel eller underhåll* (kräver Entra ID P1, som ingår i E5). Tilldelade grupper fylls från `Gruppmedlemskap.csv`.
- **Licenser:** Koppla licenserna till grupperna SG-Licens-E5, SG-Licens-F3 och SG-Licens-P1-Adm (gruppbaserad licensiering).
- **Villkorlig åtkomst:** Skapa reglerna i `Villkorlig_atkomst.csv` i läget *endast rapport* först. Då syns effekten i inloggningsloggarna utan att någon låses ute. Undanta alltid två nödåtkomstkonton.

```powershell
New-MgGroup -DisplayName "SG-Plats-Edsbyn" -MailEnabled:$false -MailNickname "sg-plats-edsbyn" `
    -SecurityEnabled -GroupTypes "DynamicMembership" `
    -MembershipRule 'user.officeLocation -eq "Edsbyn"' -MembershipRuleProcessingState "On"
```

### 5. Gäster

```powershell
Import-Csv .\gaster\Gaster.csv -Delimiter ';' -Encoding UTF8 | ForEach-Object {
    New-MgInvitation -InvitedUserEmailAddress $_.'E-post' -InvitedUserDisplayName $_.Namn `
        -InviteRedirectUrl "https://myapps.microsoft.com" -SendInvitationMessage:$false
}
```

### 6. Det som inte går att läsa in direkt

| Dataset | Hur det kan användas |
| --- | --- |
| Enheter | Riktiga enheter måste registreras i Intune. Använd `Enheter.csv` för att testa tillgångs- och CMDB-system, eller registrera några virtuella maskiner som testenheter |
| Utbildningar | Läs in i utbildningsportalen eller HR-systemet som testas |
| Ärenden | Importera till en testinstans av ServiceNow eller till det ärendesystem som testas |
| Behörighetspaket | Bygg som åtkomstpaket i Entra ID Governance (kräver licens för ID Governance) eller som roller i Omada |
| Avvikelser (facit) | Använd för att kontrollera resultatet. Ge aldrig facit till systemet som testas |

### 7. Testa och städa

1. Kör testerna, till exempel att det nya systemet hittar de 44 avvikelserna, att villkorlig åtkomst fungerar som förväntat och att onboarding och offboarding går igenom.
2. Jämför resultatet med `Avvikelser_facit.csv`.
3. Ta bort allt när testet är klart:

```powershell
Get-MgUser -All -Filter "companyName eq 'SweDin Testdata'" -ConsistencyLevel eventual -CountVariable n |
    ForEach-Object { Remove-MgUser -UserId $_.Id }
```

Raderade konton ligger kvar i papperskorgen i 30 dagar och kan tömmas där om tenanten ska återanvändas direkt.

## Saker att tänka på

- **Repot är publikt.** All data är fiktiv, men mobilnumren är slumpade och kan råka tillhöra verkliga personer. README varnar för att ringa dem.
- **Domäner som inte går att nå:** Domänen swedin.flyg och leverantörernas domäner på .example kan inte nå verkliga sidor eller brevlådor.
- **Facit i testdata:** Facit över de avsiktliga felen ska inte ges till det system som testas.
