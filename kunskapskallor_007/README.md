# Kunskapskällor för onboardingagenten 007

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Mappen innehåller färdiga filer att ladda upp i Copilot Studio när man bygger exempelagenten 007. Filerna är exporter av datan i resten av repot, så uppdatera dem om datan ändras.

- `007_instruktioner.txt` klistras in i fältet **Instructions**. Den laddas inte upp som kunskapskälla.
- De övriga 18 filerna laddas upp under **Knowledge**, med namn och beskrivning enligt tabellen.

| Källa | Fil | Beskrivning i Copilot Studio |
| --- | --- | --- |
| Behörighet per roll | Behorighet_per_roll.xlsx | Vilka system och behörigheter varje IT-grupp behöver, hur de beställs och ledtid i dagar |
| Nyanställda | Nyanstallda.xlsx | 60 fiktiva nyanställda med grupp, chef, flygplats, startdatum, paket, sista beställningsdag och status |
| Medarbetare | Medarbetare.xlsx | 80 fiktiva medarbetare på IT med titel, grupp och närmaste chef |
| Externa applikationer | Externa_applikationer.xlsx | 15 externa appar och leverantörsportaler med MFA-metod, vem som skapar kontot och ledtid |
| MFA för nyanställda | MFA_onboarding.docx | Hur man registrerar MFA dag 1: tillfällig kod, Authenticator, nyckel (passkey) och FIDO2, samt vad man gör om telefonen försvinner |
| Distansarbete och VPN | VPN_instruktion.docx | Vem som får arbeta hemifrån, VPN-profilerna Kontor och Admin, hur VPN beställs och kommer igång, samt felsökning |
| Säkerhetsprövning och registerkontroll | Sakerhetsprovning_och_registerkontroll.docx | Säkerhetsklasser, statusar för registerkontroll och vad man gör om prövningen inte är klar |
| Gäster | Gaster.xlsx | 40 fiktiva gäster (konsulter, leverantörer, flygbolag, revisorer) med bolag, roll, värd, gästpaket, giltighet och MFA |
| Verksamhet | Verksamhet.xlsx | 176 fiktiva medarbetare utanför IT, varav 76 flyttade från IT, med chef, grupp, placering och verksamhetsadministratörer per system |
| SaaS-tjänster | SaaS_tjanster.xlsx | 5 molntjänster med SSO, licenser, verksamhetsägare och systemförvaltare |
| Behörighetspaket | Behorighetspaket.xlsx | Paket som samlar behörigheter per roll, flygplats och tillägg, med attest, ledtid och beställningslänk |
| Behörighet per roll – flygsystem | Behorighet_per_roll_flygsystem.xlsx | Vilka av de 30 flygsystemen varje IT-grupp behöver, med beställningslänk och ledtid |
| Flygsystem | Flygsystem.xlsx | 30 system för flygplatsdriften med ägare, systemförvaltare, klassning enligt LIS och beställningslänk |
| Länkar | Lankar.docx | Portaler, funktionsbrevlådor och Teams-kanaler, till exempel Omada, ServiceNow och passerkort per flygplats |
| Flygplatser | Flygplatser.docx | Vad som gäller på Edsbyn, Öregrund och Bohus: IT på plats, passerkort, trafiktider |
| Systemregister | Systemregister.xlsx | Alla 59 system med ägare, systemförvaltare och klassning enligt LIS; alla sitter på huvudkontoret i Edsbyn |
| Systemdokumentation | 03_Systemdokumentation.docx | Detaljer om fem centrala system: skyddsåtgärder, kontinuitet och kända luckor |
| Befattningsbeskrivning | 04_Befattningsbeskrivning_Servicedesktekniker.docx | Arbetsuppgifter, gränser och vägen till startbanan för servicedesk |

Hur agenten byggs och testas står i `05_Cheatsheet_007_Copilot_Studio.docx` och [markdown/05_Cheatsheet_007_Copilot_Studio.md](../markdown/05_Cheatsheet_007_Copilot_Studio.md).
