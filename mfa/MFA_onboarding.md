# MFA för nyanställda – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Alla på SweDin Airports loggar in med MFA, alltså lösenord plus något du har. Rutinen är påhittad och är testdata för införande av nya system inom flyget. Adresserna använder den påhittade domänen `swedin.flyg` och leder aldrig någonstans.

**Kortversion:** Dag 1 får du en tillfällig engångskod av din chef. Med den registrerar du Microsoft Authenticator på `https://mfa.swedin.flyg`. Tekniker med administratörsroll eller tillgång till flygsidans system får dessutom en FIDO2-säkerhetsnyckel.

## Vilken MFA-metod gäller för dig?

Kraven styrs av LIS. Ju högre klassning ett system har, desto starkare måste metoden vara.

| Du arbetar med | Klassning enligt LIS | Metod som krävs | Exempel |
| --- | --- | --- | --- |
| Vanliga kontorssystem | K1–K2 | Microsoft Authenticator med nummermatchning | E-post, Teams, ServiceNow, Workday |
| System med administratörsroll | K3 | Nyckel (passkey) i Authenticator eller FIDO2-säkerhetsnyckel | Entra ID, Intune-administratör, CyberArk |
| Flygsidans och säkerhetsskyddade system | K3 med säkerhetsskydd | FIDO2-säkerhetsnyckel, alltid | Passersystem, AGL, bagagestyrning, kartplattformen |
| Externa appar med eget konto | Enligt leverantören | Leverantörens MFA, med koden i Authenticator | Leverantörsportaler, se [externa applikationer](../externa_appar/README.md) |

SMS och röstsamtal är inte tillåtna som MFA-metod, eftersom de är lätta att avlyssna och kapa.

## Steg för steg

### Före dag 1 (chefen)

1. Chefen beställer grundpaketet och rollpaketet i Omada. Användarkontot skapas automatiskt från HR-systemet.
2. Om rollen kräver FIDO2-nyckel beställer chefen den i ServiceNow: https://servicenow.swedin.flyg/sp?id=fido2. Nyckeln levereras till servicedesk på den flygplats där personen ska arbeta.
3. Servicedesk skapar en **tillfällig åtkomstkod (Temporary Access Pass, TAP)**. Den gäller i 8 timmar från första inloggningen och kan bara användas en gång. Chefen får koden och lämnar den personligen dag 1. Koden skickas aldrig via e-post eller SMS.

### Dag 1 (den nyanställda)

1. Installera **Microsoft Authenticator** från App Store eller Google Play på din tjänstetelefon.
2. Gå till **https://mfa.swedin.flyg** på din dator och logga in med ditt användarnamn och den tillfälliga koden.
3. Välj **Lägg till inloggningsmetod → Microsoft Authenticator** och skanna QR-koden med appen.
4. Testa: logga in på https://mail.swedin.flyg. Godkänn i appen genom att skriva in **siffran som visas på skärmen** (nummermatchning).
5. Välj ett nytt lösenord på minst 14 tecken.
6. Om du har en administratörsroll: lägg också till en **nyckel (passkey)** i Authenticator under **Lägg till inloggningsmetod → Nyckel**.

### FIDO2-säkerhetsnyckel (tekniker på flygsidan och administratörer)

1. Hämta nyckeln hos servicedesk på din flygplats. Ta med legitimation.
2. Gå till https://mfa.swedin.flyg → **Lägg till inloggningsmetod → Säkerhetsnyckel**.
3. Sätt i nyckeln, välj en PIN-kod på minst 6 siffror och rör vid nyckeln när den blinkar.
4. Registrera gärna en **reservnyckel**. Den förvaras inlåst hos säkerhetsenheten i Edsbyn.
5. Logga in en gång på ett system som kräver nyckeln, till exempel https://maps.geoair.example, för att testa.

### Externa appar med eget leverantörskonto

1. Leverantören skickar en inbjudan till din jobbadress när systemförvaltaren har beställt kontot. Det tar 5–20 dagar.
2. Öppna inbjudan, välj lösenord och välj **app för autentisering** som MFA-metod.
3. Skanna QR-koden med **Microsoft Authenticator**. Koden visas då bredvid dina andra konton i appen.
4. Spara leverantörens reservkoder i lösenordshanteraren, inte på papper eller i en vanlig fil.

## Gäster

Konsulter, leverantörer, flygbolag och revisorer får ett gästkonto (Entra B2B) och använder en av tre metoder, se [gäster](../gaster/README.md):

| Metod | Gäller |
| --- | --- |
| Hemorganisationens MFA | Bolag vars MFA SweDin litar på via cross-tenant-förtroende. Inget extra att registrera |
| Authenticator i SweDins katalog | Gäster vars organisation saknar godkänd MFA, till exempel flygbolag och revisorer. Registreras vid första inloggningen |
| Utlånad FIDO2-nyckel | Leverantörer som når system med säkerhetsskydd. Hämtas hos servicedesk och lämnas tillbaka när uppdraget slutar |

## Särskilda fall

| Situation | Gör så här |
| --- | --- |
| Skiftpersonal i driftcentralen eller terminalen utan tjänstetelefon | Använd FIDO2-nyckel i stället för Authenticator |
| Du har tappat bort telefonen eller nyckeln | Ring servicedesk på anknytning 100, dygnet runt. De spärrar metoden och ger dig en ny tillfällig kod efter identitetskontroll |
| Du får en MFA-förfrågan som du inte själv har startat | Neka förfrågan och rapportera direkt till it-sakerhet@swedin.flyg |
| Du byter telefon | Lägg till den nya telefonen på https://mfa.swedin.flyg innan du tar bort den gamla |
| Du ska arbeta utomlands | Inget särskilt behövs. Inloggning från länder utanför EU kräver dock nyckel eller FIDO2 |

## Kontakt

- Servicedesk: servicedesk@swedin.flyg, anknytning 100 (dygnet runt)
- Säkerhetsenheten, FIDO2-reservnycklar: passerkort.edsbyn@swedin.flyg
- IT-säkerhet, misstänkta MFA-förfrågningar: it-sakerhet@swedin.flyg
