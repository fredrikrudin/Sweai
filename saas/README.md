# SaaS-tjänster – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

5 påhittade molntjänster (SaaS) som verksamheten använder. Till skillnad från de [externa applikationerna](../externa_appar/README.md) är de upphandlade av SweDin Airports och används av egen personal. Leverantörer, adresser och belopp är fiktiva; adresserna slutar på `.example` och leder aldrig någonstans.

Gemensamt för alla fem:

- **Inloggning:** SSO via Entra ID, så användarna loggar in med sitt vanliga konto och sin vanliga MFA.
- **Konton:** Skapas och tas bort automatiskt via SCIM när behörigheten attesteras eller tas bort i Omada.
- **Data:** Lagras inom EU. Tjänster med personuppgifter har personuppgiftsbiträdesavtal (PUB-avtal).
- **Ansvar:** En verksamhetsägare (avdelningschef) äger tjänsten, och en systemförvaltare på IT ansvarar för inloggning, integration och säkerhet.

Total licenskostnad: 751 000 kr per år.

| ID | Tjänst | Zon | Syfte | Verksamhetsägare | Systemförvaltare (IT) | KRT | Licenser | Kostnad/år (kr) | Avtal till |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SAAS001 | [QueueCast](https://swedin.queuecast.example) | MOLN | Realtidsprognoser för köer i säkerhetskontrollen och bemanningsförslag | Tobias Nilsson (Chef säkerhetskontroll) | Ida Norberg (ida.norberg@swedin.flyg) | K1-R2-T2 | 3 | 180 000 | 2027-12-31 |
| SAAS002 | [CrewSync](https://swedin.crewsync.example) | MOLN | Schemaapp för markpersonal: skiftbyten, frånvaro och notiser i mobilen | Lisa Sandström (Chef markservice) | Oskar Wiśniewski (oskar.wisniewski@swedin.flyg) | K2-R2-T2 | 120 | 210 000 | 2028-03-31 |
| SAAS003 | [AeroForms](https://swedin.aeroforms.example) | MOLN | Digitala checklistor och inspektioner på flygsidan, med foto och GPS | Senad Popović (Chef teknik och fastighet) | Viktor Heikkinen (viktor.heikkinen@swedin.flyg) | K1-R3-T2 | 60 | 145 000 | 2027-12-31 |
| SAAS004 | [TerminalChat](https://swedin.terminalchat.example) | MOLN | Kundtjänstchatt och vanliga frågor för resenärer på webb och i terminalen | Birgitta Norlin (Chef terminal och kundservice) | Magnus Sjöberg (magnus.sjoberg@swedin.flyg) | K2-R2-T2 | 25 | 96 000 | 2027-06-30 |
| SAAS005 | [VendorVault](https://swedin.vendorvault.example) | MOLN | Riskbedömning och uppföljning av leverantörer, inklusive säkerhetsskyddsavtal | Mikael Sandström (Säkerhetschef) | Karl Wallin (karl.wallin@swedin.flyg) | K3-R2-T1 | 15 | 120 000 | 2027-06-30 |

Alla kolumner finns i `SaaS_tjanster.xlsx`, `SaaS_tjanster.csv` och bladet SaaS-tjänster i `02_Organisation_och_system.xlsx`.

## Kolumner

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| Tjänst | SaaS-tjänstens namn |
| Zon | Nätverkszon där systemet finns (se sakerhet/README.md) |
| Leverantör | Fiktiv leverantör |
| Syfte | Vad tjänsten används till |
| Adress | Fiktiv webbadress |
| Inloggning | Hur användarna loggar in |
| MFA | MFA-metod enligt roll |
| Provisionering | Hur konton skapas och tas bort |
| Licensmodell | Hur licenserna räknas |
| Antal licenser | Antal licenser |
| Kostnad per år (kr) | Fiktiv kostnad per år |
| Datalagring | Var data lagras |
| Personuppgifter | Om tjänsten behandlar personuppgifter och om PUB-avtal finns |
| KRT enligt LIS | Klassning enligt LIS, till exempel K2-R3-T3 |
| Behörighetsroller | Roller som finns i systemet |
| Verksamhetsägare | Avdelningschef som äger tjänsten |
| Verksamhetsägarens e-post | Verksamhetsägarens e-post |
| Ägande grupp på IT | IT-grupp som förvaltar tjänsten |
| Systemförvaltare | Ansvarig systemförvaltare på IT |
| E-post systemförvaltare | Systemförvaltarens e-post |
| Mobil systemförvaltare | Systemförvaltarens mobil |
| Avtal till | Avtalets slutdatum |
| Beställningslänk | Fiktiv länk till beställning i Omada |
