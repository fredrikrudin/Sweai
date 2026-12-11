# Externa applikationer – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

15 påhittade externa applikationer, till exempel leverantörsportaler, flygbolagsportaler och myndighetstjänster. De ligger utanför SweDin Airports nät och kräver alltid MFA. Leverantörerna och adresserna är fiktiva; adresserna använder domänen `.example` och leder aldrig någonstans.

Det finns två slags inloggning:

- **Inloggning via Entra ID (SSO), 6 appar:** Man loggar in med sitt vanliga konto och sin vanliga MFA. Kontot skapas när behörigheten attesteras i Omada.
- **Eget konto hos leverantören, 9 appar:** Leverantören skapar kontot efter beställning, vilket tar 5–20 dagar. Leverantörens MFA registreras separat, se [MFA-guiden](../mfa/MFA_onboarding.md).

Samma data finns som `Externa_applikationer.csv`.

| ID | Applikation | Leverantör | Zon | MFA-metod | SSO | Kontot skapas av | Ledtid | Används av | Systemförvaltare | KRT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EXT001 | [Leverantörsportal incheckning](https://portal.gatewise.example) | Gatewise Solutions | INTERNET | Leverantörens egen MFA (kod i Authenticator) | Nej | Leverantören, efter beställning från systemförvaltaren | 10 | Incheckning och gate; Teknisk support i terminal | Mikael Engström (mikael.engstrom@swedin.flyg) | K2-R2-T2 |
| EXT002 | [Leverantörsportal bagage](https://support.conveyra.example) | Conveyra Systems | INTERNET | FIDO2-säkerhetsnyckel | Nej | Leverantören, efter beställning från systemförvaltaren | 10 | Bagagesystem | Burak Yilmaz (burak.yilmaz@swedin.flyg) | K2-R3-T2 |
| EXT003 | [Flygbolagsportal för samordning](https://airlinehub.swedin.flyg) | AirlineHub (gemensam portal) | DMZ | Microsoft Authenticator (SSO via Entra ID) | Ja | Omada med chefsattest | 3 | Flyginformation och skyltning; Driftcentral 24/7 | Omar Saleh (omar.saleh@swedin.flyg) | K2-R3-T3 |
| EXT004 | [Europeisk flödesportal (nätverksdata)](https://b2b.netflow-europe.example) | NetFlow Europe | INTERNET | Certifikat och leverantörens MFA | Nej | Leverantören, efter ansökan via slotkoordinatorn | 15 | Flyginformation och skyltning | Nikos Papadopoulos (nikos.papadopoulos@swedin.flyg) | K2-R3-T3 |
| EXT005 | [Myndighetsportal för flygplatstillstånd](https://e-tjanst.luftfartsmyndighet.example) | Luftfartsmyndighetens e-tjänst (fiktiv) | INTERNET | E-legitimation (fiktiv BankID-motsvarighet) | Nej | Personen själv med e-legitimation; behörighet ges av flygsäkerhetschefen | 5 | IT-säkerhet; Ekonomi- och HR-system; Dataskydd | Gustav Zielinski (gustav.zielinski@swedin.flyg) | K2-R3-T2 |
| EXT006 | [Väderleverantörens portal](https://pro.nordmet.example) | NordMet Aviation | INTERNET | Microsoft Authenticator (SSO via Entra ID) | Ja | Omada med chefsattest | 2 | Flyginformation och skyltning; Driftcentral 24/7 | Anna Hedlund (anna.hedlund@swedin.flyg) | K0-R3-T3 |
| EXT007 | [Molnleverantörens supportportal](https://azure-support.swedin.flyg) | Microsoft Azure Support (exempel) | MOLN | Microsoft Authenticator med nyckel (passkey) | Ja | Omada med chefsattest | 3 | Server, lagring och moln; Integration | Viktor Hellberg (viktor.hellberg@swedin.flyg) | K2-R2-T2 |
| EXT008 | [Nätverksleverantörens portal](https://kund.fibernord.example) | FiberNord Operator | INTERNET | Leverantörens egen MFA (kod i Authenticator) | Nej | Leverantören, efter beställning från systemförvaltaren | 7 | Nätverk och kommunikation; Driftcentral 24/7 | Marta Wiśniewski (marta.wisniewski@swedin.flyg) | K2-R2-T3 |
| EXT009 | [Hotinformation och CERT-portal](https://portal.cyberwatch.example) | CyberWatch Norden | INTERNET | FIDO2-säkerhetsnyckel | Nej | Leverantören, efter beställning från säkerhetschefen | 10 | IT-säkerhet; Cybersäkerhet | Malin Lindahl (malin.lindahl@swedin.flyg) | K3-R2-T1 |
| EXT010 | [Leverantörsportal flygfältsbelysning](https://service.lumatech.example) | Lumatech AGL | INTERNET | FIDO2-säkerhetsnyckel | Nej | Leverantören, efter beställning från systemförvaltaren | 15 | Passer- och säkerhetssystem | Yonas Haile (yonas.haile@swedin.flyg) | K2-R3-T2 |
| EXT011 | [Bränsleleverantörens portal](https://kund.nordicjetfuel.example) | Nordic Jet Fuel | INTERNET | Leverantörens egen MFA (kod i Authenticator) | Nej | Leverantören, efter beställning från systemförvaltaren | 7 | Integration; Ekonomi- och HR-system | Dilan Barzani (dilan.barzani@swedin.flyg) | K2-R2-T2 |
| EXT012 | [Upphandlingsportal](https://tendsign.swedin.flyg) | Visma TendSign (exempel) | MOLN | Microsoft Authenticator (SSO via Entra ID) | Ja | ServiceNow-beställning | 2 | Styrning och leverantörer | Ulrika Laaksonen (ulrika.laaksonen@swedin.flyg) | K2-R2-T1 |
| EXT013 | [Utbildningsportal flygplatssäkerhet](https://learn.aerolearn.example) | AeroLearn | MOLN | Microsoft Authenticator (SSO via Entra ID) | Ja | Automatiskt vid anställning | 0 | Alla i IT | Gustav Sjöberg (gustav.sjoberg@swedin.flyg) | K1-R2-T1 |
| EXT014 | [Kodplattform för leverantörer](https://github.swedin.flyg) | GitHub Enterprise (exempel) | MOLN | Microsoft Authenticator med nyckel (passkey) | Ja | ServiceNow-beställning | 1 | Utveckling; Integration; Data, analys och AI | Arash Tehrani (arash.tehrani@swedin.flyg) | K2-R3-T1 |
| EXT015 | [Kartplattform för flygplatsen](https://maps.geoair.example) | GeoAir Maps | INTERNET | FIDO2-säkerhetsnyckel | Nej | Omada med chefsattest och säkerhetsprövning | 20 | Nätverk och kommunikation; Passer- och säkerhetssystem; Bagagesystem | Johanna Holm (johanna.holm@swedin.flyg) | K3-R2-T1 |

Samma data finns som `Externa_applikationer.csv`.

## Kolumner

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| Applikation | Applikationens namn |
| Zon | Nätverkszon där systemet finns (se sakerhet/README.md) |
| Leverantör | Fiktiv leverantör |
| Syfte | Vad tjänsten används till |
| Adress | Fiktiv webbadress |
| MFA-metod | Vilken MFA som krävs |
| Inloggning via Entra ID (SSO) | Om inloggning sker med SweDins konto (Ja/Nej) |
| Kontot skapas av | Vem som skapar kontot |
| Ledtid (dagar) | Ledtid i arbetsdagar från beställning till behörighet |
| Används av | Grupper som använder applikationen |
| Ägande grupp | IT-grupp som äger systemet |
| Systemförvaltare | Ansvarig systemförvaltare på IT |
| E-post systemförvaltare | Systemförvaltarens e-post |
| KRT enligt LIS | Klassning enligt LIS, till exempel K2-R3-T3 |
| Beställningslänk | Fiktiv länk till beställning i Omada |
