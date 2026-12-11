# Använda SweDin Airports testdata i en test-tenant

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Guiden beskriver hur testdatan i [fredrikrudin/Sweai](https://github.com/fredrikrudin/Sweai) kan läsas in och användas i en separat test-tenant för Entra ID och Microsoft 365. All data är fiktiv. Läs aldrig in den i produktionsmiljön.

## 1. Skaffa en test-tenant

| Alternativ | Passar för | Att tänka på |
| --- | --- | --- |
| Microsoft 365 Developer Program (E5-sandlåda) | Tester av Entra ID, Intune, villkorlig åtkomst och Copilot Studio | Ger 25 E5-licenser. Bara den som uppfyller kraven får en sandlåda, till exempel prenumeranter på Visual Studio Professional eller Enterprise ([Microsoft Learn, FAQ](https://learn.microsoft.com/sv-se/office/developer-program/office-365-developer-program-faq)) |
| Egen testtenant med provlicenser | Längre tester och flera administratörer | Skapa en ny tenant och aktivera provversioner av E5, F3 och Entra ID P1 |
| Organisationens befintliga testtenant | Tester nära produktionsuppsättningen | Kontrollera att den är helt skild från produktion och att testdatan får läsas in där |

## 2. Anpassa datan till tenanten

- **Domänen:** `swedin.flyg` och `swedin.onmicro.flyg` kan inte verifieras, eftersom `.flyg` inte är en riktig toppdomän. Byt suffixet mot tenantens egen domän, till exempel `fornamn.efternamn@swedintest.onmicrosoft.com`.
- **Licenser:** En sandlåda har bara 25 E5-licenser. Skapa alla 310 konton olicensierade och licensiera ett urval, till exempel en grupp, en chef och några nyanställda.
- **Mobilnummer:** Lägg inte in mobilnumren i fältet `mobilePhone` eller som MFA-metod. De är slumpade och kan tillhöra verkliga personer.
- **Gäster:** Gästernas adresser på `.example` kan inte ta emot e-post. Bjud in dem utan att skicka inbjudan.
- **Märkning:** Sätt till exempel `companyName = "SweDin Testdata"` på alla konton, så att de är lätta att hitta och ta bort.

## 3. Läs in användare med Microsoft Graph PowerShell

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

## 4. Grupper, licenser och villkorlig åtkomst

- **Grupper:** Skapa grupperna i `testdata/Grupper.csv`. Dynamiska grupper skapas med regeln i kolumnen *Regel eller underhåll* (kräver Entra ID P1, som ingår i E5). Tilldelade grupper fylls från `Gruppmedlemskap.csv`.
- **Licenser:** Koppla licenserna till grupperna SG-Licens-E5, SG-Licens-F3 och SG-Licens-P1-Adm (gruppbaserad licensiering).
- **Villkorlig åtkomst:** Skapa reglerna i `Villkorlig_atkomst.csv` i läget *endast rapport* först. Då syns effekten i inloggningsloggarna utan att någon låses ute. Undanta alltid två nödåtkomstkonton.

```powershell
New-MgGroup -DisplayName "SG-Plats-Edsbyn" -MailEnabled:$false -MailNickname "sg-plats-edsbyn" `
    -SecurityEnabled -GroupTypes "DynamicMembership" `
    -MembershipRule 'user.officeLocation -eq "Edsbyn"' -MembershipRuleProcessingState "On"
```

## 5. Gäster

```powershell
Import-Csv .\gaster\Gaster.csv -Delimiter ';' -Encoding UTF8 | ForEach-Object {
    New-MgInvitation -InvitedUserEmailAddress $_.'E-post' -InvitedUserDisplayName $_.Namn `
        -InviteRedirectUrl "https://myapps.microsoft.com" -SendInvitationMessage:$false
}
```

## 6. Det som inte går att läsa in direkt

| Dataset | Hur det kan användas |
| --- | --- |
| Enheter | Riktiga enheter måste registreras i Intune. Använd `Enheter.csv` för att testa tillgångs- och CMDB-system, eller registrera några virtuella maskiner som testenheter |
| Utbildningar | Läs in i utbildningsportalen eller HR-systemet som testas |
| Ärenden | Importera till en testinstans av ServiceNow eller till det ärendesystem som testas |
| Behörighetspaket | Bygg som åtkomstpaket i Entra ID Governance (kräver licens för ID Governance) eller som roller i Omada |
| Avvikelser (facit) | Använd för att kontrollera resultatet. Ge aldrig facit till systemet som testas |

## 7. Testa och städa

1. Kör testerna, till exempel att det nya systemet hittar de 44 avvikelserna, att villkorlig åtkomst fungerar som förväntat och att onboarding och offboarding går igenom.
2. Jämför resultatet med `Avvikelser_facit.csv`.
3. Ta bort allt när testet är klart:

```powershell
Get-MgUser -All -Filter "companyName eq 'SweDin Testdata'" -ConsistencyLevel eventual -CountVariable n |
    ForEach-Object { Remove-MgUser -UserId $_.Id }
```

Raderade konton ligger kvar i papperskorgen i 30 dagar och kan tömmas där om tenanten ska återanvändas direkt.
