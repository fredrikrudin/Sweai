# SaaS-tjänster – SweDin Airports

5 påhittade molntjänster (SaaS) som verksamheten använder. Till skillnad från de [externa applikationerna](../externa_appar/README.md) är de upphandlade av SweDin Airports och används av egen personal. Leverantörer, adresser och belopp är fiktiva; adresserna slutar på `.example` och leder aldrig någonstans.

Gemensamt för alla fem:

- **Inloggning:** SSO via Entra ID, så användarna loggar in med sitt vanliga konto och sin vanliga MFA.
- **Konton:** Skapas och tas bort automatiskt via SCIM när behörigheten attesteras eller tas bort i Omada.
- **Data:** Lagras inom EU. Tjänster med personuppgifter har personuppgiftsbiträdesavtal (PUB-avtal).
- **Ansvar:** En verksamhetsägare (avdelningschef) äger tjänsten, och en systemförvaltare på IT ansvarar för inloggning, integration och säkerhet.

Total licenskostnad: 751 000 kr per år.

| ID | Tjänst | Syfte | Verksamhetsägare | Systemförvaltare (IT) | KRT | Licenser | Kostnad/år (kr) | Avtal till |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SAAS001 | [QueueCast](https://swedin.queuecast.example) | Realtidsprognoser för köer i säkerhetskontrollen och bemanningsförslag | Tobias Nilsson (Chef säkerhetskontroll) | Ida Norberg (ida.norberg@swedin.flyg) | K1-R2-T2 | 3 | 180 000 | 2027-12-31 |
| SAAS002 | [CrewSync](https://swedin.crewsync.example) | Schemaapp för markpersonal: skiftbyten, frånvaro och notiser i mobilen | Lisa Sandström (Chef markservice) | Oskar Wiśniewski (oskar.wisniewski@swedin.flyg) | K2-R2-T2 | 120 | 210 000 | 2028-03-31 |
| SAAS003 | [AeroForms](https://swedin.aeroforms.example) | Digitala checklistor och inspektioner på flygsidan, med foto och GPS | Senad Popović (Chef teknik och fastighet) | Viktor Heikkinen (viktor.heikkinen@swedin.flyg) | K1-R3-T2 | 60 | 145 000 | 2027-12-31 |
| SAAS004 | [TerminalChat](https://swedin.terminalchat.example) | Kundtjänstchatt och vanliga frågor för resenärer på webb och i terminalen | Birgitta Norlin (Chef terminal och kundservice) | Magnus Sjöberg (magnus.sjoberg@swedin.flyg) | K2-R2-T2 | 25 | 96 000 | 2027-06-30 |
| SAAS005 | [VendorVault](https://swedin.vendorvault.example) | Riskbedömning och uppföljning av leverantörer, inklusive säkerhetsskyddsavtal | Mikael Sandström (Säkerhetschef) | Karl Wallin (karl.wallin@swedin.flyg) | K3-R2-T1 | 15 | 120 000 | 2027-06-30 |

Alla kolumner finns i `SaaS_tjanster.xlsx`, `SaaS_tjanster.csv` och bladet SaaS-tjänster i `02_Organisation_och_system.xlsx`.
