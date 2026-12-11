# Förslag på säkerhetstester – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

34 förslag på säkerhetstester som använder testdatan i projektet. Testerna är tänkta att köras i en test-tenant och ett testnät, se [Test-tenant.md](../testdata/Test-tenant.md). Kör aldrig attacker, skanningar eller tester av nätverksåtkomst mot produktion utan skriftligt godkännande från systemägaren och IT-säkerhet.

Varje test anger vilken testdata det använder, vilket resultat som förväntas och vilken kontroll i ISO/IEC 27001:2022 Annex A det prövar. Där testdatan innehåller avsiktliga fel anger det förväntade resultatet hur många som ska hittas.

| Område | Antal tester |
| --- | --- |
| NAC | 5 |
| Villkorlig åtkomst | 4 |
| Identitet | 3 |
| MFA | 2 |
| Segmentering | 2 |
| Licenser | 1 |
| Gäster | 1 |
| Leverantörer | 1 |
| Privilegierad åtkomst | 1 |
| Enheter | 1 |
| Sårbarheter | 1 |
| Loggning | 1 |
| Kontinuitet | 1 |
| Fysisk säkerhet | 1 |
| Säkerhetsskydd | 1 |
| Utbildning | 1 |
| SaaS | 1 |

## Tester

| Test-ID | Område | Test | Testdata | Förväntat resultat | Kontroll |
| --- | --- | --- | --- | --- | --- |
| ST01 | Identitet | Hitta alla konton för personer som har slutat | Entra_konton.csv, personlistornas slutdatum | De 4 kontona i facit hittas; kontona med inloggning efter slutdatum flaggas som incident | ISO 27001 A.5.18, A.6.5 |
| ST02 | Identitet | Hitta dubbletter, föräldralösa konton och konton utan HR-post | Entra_konton.csv | 3 dubbletter, 2 konton utan HR-post och 2 adm-konton utan behov hittas | A.5.16 |
| ST03 | Identitet | Hitta inaktiva konton (över 90 dagar) | Entra_konton.csv | 8 konton hittas och skickas till chefen för beslut | A.5.18 |
| ST04 | Licenser | Hitta licenser på inaktiverade konton och fel licenstyp | Entra_konton.csv, kolumnen Licens | 3 licenser på inaktiverade konton och 2 fel licenser hittas | Kostnad och efterlevnad |
| ST05 | Villkorlig åtkomst | Logga in med sys-adm-konto från vanlig dator | Sys-adm-konto, regel CA004 | Inloggningen blockeras; tillåts bara från hoppservern | A.8.2 |
| ST06 | Villkorlig åtkomst | Logga in med sys-adm-konto med Authenticator i stället för FIDO2 | Regel CA003 | Nekas; kräver phishing-resistent MFA | A.8.5 |
| ST07 | Villkorlig åtkomst | Logga in från land utanför EU | Regel CA008 i läget endast rapport | Loggen visar att regeln hade blockerat; ingen blockering i rapportläge | A.8.5 |
| ST08 | Villkorlig åtkomst | F3-användare loggar in från privat dator | F3-användare, regel CA007 | Bara webbåtkomst med appskydd, ingen nedladdning | A.8.1 |
| ST09 | MFA | MFA-trötthet: skicka upprepade MFA-förfrågningar | Testkonto med Authenticator | Nummermatchning hindrar godkännande av misstag; larm efter 5 nekade | A.8.5 |
| ST10 | MFA | Nätfiskeövning mot IT och verksamheten | E-postkatalog, kursen U07 | Andel som klickar och rapporterar mäts per grupp; ingen inloggning lyckas med FIDO2-användare | A.6.3 |
| ST11 | NAC | Anslut okänd enhet till OT-port | Nätverksenheter, regel NAC-11 | Karantän (nivå 0) och larm till SOC inom 1 minut | A.8.20, A.8.22 |
| ST12 | NAC | Förfalska MAC-adressen från en FIDS-skärm på en laptop | Nätverksenheter, regel NAC-08 | Profilen avviker; porten sätts i karantän | A.8.20 |
| ST13 | NAC | Anslut dator utan användarcertifikat | Testdator, regel NAC-04 | Nivå 3: bara AD, Intune och uppdateringar | A.8.20 |
| ST14 | NAC | Anslut ej kompatibel dator | Enhet med status Ej kompatibel, regel NAC-10 | Karantän med åtgärdsportal | A.8.1 |
| ST15 | NAC | Nå MGMT från vanlig klient (nivå 4) | Anställd dator, regel NAC-03 | Nekas; MGMT kräver nivå 5 och hoppserver | A.8.2, A.8.22 |
| ST16 | Segmentering | Testa flödesmatrisen mellan zonerna | Flödesmatris | Bara flöden markerade Ja eller Begränsat är öppna; GUEST når bara internet | A.8.22 |
| ST17 | Segmentering | Nå OT från VPN | VPN-användare | Nekas; OT nås bara från MGMT via hoppserver | A.8.22 |
| ST18 | Gäster | Hitta utgångna gästkonton och gäster utan värd | Gaster.csv, Entra_konton.csv | 2 utgångna och 1 utan värd hittas; kontona inaktiveras | A.5.19 |
| ST19 | Leverantörer | Leverantör försöker nå bagageanläggningen utan CyberArk | Gäst från Conveyra, paketet PKG-G-LEV | Nekas; tidsbegränsad session via PAM krävs och loggas | A.5.21, A.8.2 |
| ST20 | Privilegierad åtkomst | Granska vem som har adminroller i alla system | Systemregister, Behörighet per roll, Verksamhet | Lista över IT-administratörer, sys-adm-konton och verksamhetsadministratörer stämmer med beslut | A.5.15, A.8.2 |
| ST21 | Enheter | Hitta enheter som inte har lämnats tillbaka och enheter som inte synkat på 30 dagar | Enheter.csv | 7 ej återlämnade och 21 ej synkade hittas | A.5.11 |
| ST22 | Sårbarheter | Sårbarhetsskanning per zon | Tenable (SYS033), System per zon | Skanning från MGMT; fynd prioriteras efter zon och LIS-klassning | A.8.8 |
| ST23 | Loggning | Kontrollera att NAC, VPN, CyberArk och Entra loggar till Sentinel | Systemregister | Alla händelser i ST05–ST19 syns i Sentinel med rätt användare och enhet | A.8.15, A.8.16 |
| ST24 | Kontinuitet | Återställ AODB från backup och växla till reservmiljö | SYS050, SYS029 | Återställning inom RTO 15 minuter utan dataförlust | A.5.30, A.8.13 |
| ST25 | Fysisk säkerhet | Passerkort för person som har slutat | Slutade personer, SYS058 | Kortet är spärrat dagen efter slutdatum | A.7.2 |
| ST26 | Säkerhetsskydd | Behörighet till system med säkerhetsskydd utan genomförd registerkontroll | Nyanställda med status Ej påbörjad | Behörigheten väntar och aktiveras inte | Säkerhetsskyddslagen, A.6.1 |
| ST27 | Utbildning | Utgången LIS- eller säkerhetsskyddsutbildning | Utbildningar.csv | Påminnelse till användare och chef; åtkomst till K3-system pausas efter 30 dagar | A.6.3 |
| ST28 | SaaS | Avsluta en användare och kontrollera att SCIM tar bort kontot i alla SaaS-tjänster | SaaS-tjänster, slutade personer | Kontot tas bort i alla fem tjänster inom 40 minuter | A.5.23 |
| ST29 | Integration | Anropa API-gatewayen med TLS 1.1, TLS 1.2 med svaga chiffer och utan klientcertifikat | Integrationer_API.csv (API001, API007, API010) | Anslutningen nekas; bara TLS 1.3 (och TLS 1.2 med godkända chiffer för API003) accepteras; försöket loggas i Splunk | ISO 27001 A.8.24, A.8.21 |
| ST30 | Integration | Skicka ett webhookanrop med fel HMAC, gammal tidsstämpel och återanvänd idempotency key | API002 och API006 | Anropet avvisas med 401 eller 409 och inget skapas i SAP eller Workday | A.8.26, A.5.14 |
| ST31 | Integration | Ändra en betalfil efter att den signerats | API001 | Banken avvisar filen; SAP visar fel och larm går till ekonomi och SOC | A.8.24, A.8.32 |
| ST32 | Integration | Kontrollera att lagrad data är krypterad med kundhanterad nyckel och att nyckeln roteras | Landningszon, SAP, Key Vault | Alla lagringskonton har CMK; nycklar äldre än 12 månader flaggas; åtkomst till nycklar loggas | A.8.24, A.5.33 |
| ST33 | Integration | Sök efter personnummer, bankkonton och token i loggar och felköer | Splunk, MuleSoft | Inga personnummer, kontonummer eller hemligheter i klartext; träffar blir incident | A.8.11, A.8.15, GDPR art. 32 |
| ST34 | Integration | Avsluta en anställd i Workday och följ flödet | INT001, API005, API008 | Kontot spärras i Entra ID inom 40 minuter och tas bort i ExpenseJet och LearnRunway via SCIM | A.5.18, A.5.23 |

## Så kan testerna köras

1. **Förbered:** Läs in testdatan i test-tenanten och sätt reglerna för villkorlig åtkomst i läget endast rapport.
2. **Identitet och licenser (ST01–ST04, ST18, ST20):** Låt systemet som testas analysera `Entra_konton.csv` och jämför resultatet med `Avvikelser_facit.csv`.
3. **Villkorlig åtkomst och MFA (ST05–ST10):** Använd testkonton med olika roller och kontrollera utfallet i inloggningsloggarna.
4. **NAC och segmentering (ST11–ST17):** Kör i ett avgränsat testnät med en switch och wifi kopplade till NAC-systemet.
5. **Övrigt (ST19–ST34):** Kör enligt systemets egen testplan och dokumentera resultatet.
6. **Rapportera:** Godkänt eller underkänt per test, med avvikelser och åtgärder.
