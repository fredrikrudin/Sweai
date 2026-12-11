# Organisation och medarbetare på IT – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

IT-avdelningen på det påhittade bolaget SweDin Airports har 80 medarbetare, ledda av en IT-chef, med stab och tre enheter. Alla sitter på huvudkontoret i Edsbyn. Enheterna Flygplatssystem och Verksamhetssystem samt grupperna Driftcentral 24/7, Teknisk support i terminal och Styrning och leverantörer har flyttats till verksamheten, se [verksamhet](../verksamhet/README.md). Namn och uppgifter är fiktiva.

- `Medarbetare.csv` innehåller alla 80 med samtliga kolumner. Samma data finns som bladet Medarbetare i `02_Organisation_och_system.xlsx`.
- Nyanställda finns i [nyanstallda](../nyanstallda/README.md), personal utanför IT i [verksamhet](../verksamhet/README.md) och gäster i [gaster](../gaster/README.md).

## Organisation

- **Ledning** (1): Ledning (1)
- **Stab** (17): IT-säkerhet (6), Arkitektur (5), Cybersäkerhet (3), Dataskydd (3)
- **Användarservice** (28): Enhetsledning (1), Servicedesk (1st line) (15), Klient och arbetsplats (8), Mobila enheter (4)
- **Infrastruktur och drift** (23): Enhetsledning (1), Nätverk och kommunikation (8), Server, lagring och moln (9), Identitet och behörighet (5)
- **IT-servicestyrning** (11): Enhetsledning (1), Incident och problem (4), Ändring och CAB (2), Release (2), CMDB och konfiguration (2)

## Chefer

| Namn | Titel | Grupp | E-post | Mobil |
| --- | --- | --- | --- | --- |
| Maria Holm | IT-chef (CIO) | Ledning | maria.holm@swedin.flyg | 079-1998500 |
| Gustav Zielinski | Säkerhetschef IT | IT-säkerhet | gustav.zielinski@swedin.flyg | 079-5360060 |
| Liban Warsame | Chefsarkitekt | Arkitektur | liban.warsame@swedin.flyg | 079-7056747 |
| Deepa Patel | Enhetschef | Enhetsledning | deepa.patel@swedin.flyg | 079-7543956 |
| Maria Lundgren | Gruppchef | Servicedesk (1st line) | maria.lundgren@swedin.flyg | 079-0192750 |
| Ville Heikkinen | Gruppchef | Klient och arbetsplats | ville.heikkinen@swedin.flyg | 079-4900991 |
| Nikola Petrović | Teamledare | Mobila enheter | nikola.petrovic@swedin.flyg | 079-8362688 |
| Dariush Farahani | Enhetschef | Enhetsledning | dariush.farahani@swedin.flyg | 079-8238128 |
| Erik Lindqvist | Gruppchef | Nätverk och kommunikation | erik.lindqvist@swedin.flyg | 079-6679821 |
| Lena Heikkinen | Gruppchef | Server, lagring och moln | lena.heikkinen@swedin.flyg | 079-0425740 |
| Helena Lindqvist | Teamledare | Identitet och behörighet | helena.lindqvist@swedin.flyg | 079-2389286 |
| Jonas Dahl | Enhetschef | Enhetsledning | jonas.dahl@swedin.flyg | 079-4505293 |
| Maria Björk | Teamledare | Incident och problem | maria.bjork@swedin.flyg | 079-5993671 |
| Sofia Strand | Teamledare | Ändring och CAB | sofia.strand@swedin.flyg | 079-9782214 |
| Erik Ekström | Teamledare | Release | erik.ekstrom@swedin.flyg | 079-8254204 |
| Dariush Tehrani | Teamledare | CMDB och konfiguration | dariush.tehrani@swedin.flyg | 079-9157065 |
| Amira Haddad | Teamledare | Cybersäkerhet | amira.haddad@swedin.flyg | 079-2281486 |

## Sammanställning

| Uppgift | Fördelning |
| --- | --- |
| Licens | Microsoft 365 E5 80 |
| Sys-adm-konto | Nej 69, Ja 11 |
| Säkerhetsklass | Säkerhetsklass 2 6, Säkerhetsklass 3 40, Ingen 34 |
| Mobiltyp | iOS 60, Android 20 |
| Distansarbete | Nej 27, Hemma 2 dagar/vecka 43, Hemma 3–4 dagar/vecka 10 |

## Kolumner

| Kolumn | Beskrivning |
| --- | --- |
| Namn | För- och efternamn (fiktivt) |
| E-post | E-postadress, förnamn.efternamn@swedin.flyg för anställda |
| Mobil | Fiktivt mobilnummer, 079-xxxxxxx (ring inte) |
| Mobiltyp | iOS eller Android |
| MFA | MFA-metod enligt roll |
| Titel | Befattning |
| Enhet | Enhet på IT eller avdelning |
| Grupp | Grupp eller avdelning |
| Närmaste chef | Närmaste chef |
| Chefens e-post | Chefens e-post |
| Chefens mobil | Chefens mobil |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| Distansarbete | Om och hur mycket personen arbetar hemifrån |
| VPN-profil | VPN-profil: Kontor, Admin eller – |
| Säkerhetsklass | Säkerhetsklass enligt säkerhetsskyddslagen (Ingen, 3, 2) |
| Registerkontroll | Status för registerkontroll |
| Registerkontrollerad | Ja om registerkontrollen är genomförd |
| Datum registerkontroll | Datum då registerkontrollen genomfördes |
| Säkerhetskontrollerad | Ja om säkerhetsprövning eller grundutredning är klar |
| Datum säkerhetskontroll | Datum då säkerhetskontrollen blev klar |
| Badgenummer | Passerkortets nummer, EAN-13 med prefix 29 |
| Sys-adm-konto | Om personen har ett separat adminkonto (Ja/Nej) |
| Sys-adm-adress | Adminkontots adress, fornamn.efternamn@swedin.onmicro.flyg |
| Licens | Microsoft 365-licens (E5 eller F3) |
| Licens adm-konto | Licens på adminkontot (Entra ID P1) |
| Kostnadsställe | Kostnadsställe, KS-41xx för IT och KS-51xx för verksamheten |
| Anställningsform | Tillsvidare, visstid, provanställning eller säsongsanställning |
| Omfattning | Heltid eller deltid |
| Slutdatum | Sista anställningsdag, om personen slutar |
| Avslutsorsak | Orsak till avslut |
| Planerat rollbyte | Planerat byte av grupp och datum |
| Anställningsdatum | Första anställningsdag |
