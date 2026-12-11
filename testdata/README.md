# Utökad testdata – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Sju tillägg som gör testdatan användbar för att testa nya system: identitets- och behörighetshantering, HR-integration, enhetshantering, utbildningsportaler och ärendehantering. Allt är fiktivt och bygger på samma personer och system som resten av projektet.

Hur datan läses in i en test-tenant beskrivs i [Test-tenant.md](Test-tenant.md).

Alla dataset finns som CSV i den här mappen, samlade i `Testdata_utokad.xlsx` och som egna blad i `02_Organisation_och_system.xlsx`.

| Dataset | Rader | Fil |
| --- | --- | --- |
| Entra-konton | 310 | `Entra_konton.csv` |
| Avvikelser (facit) | 44 | `Avvikelser_facit.csv` |
| Enheter | 573 | `Enheter.csv` |
| Grupper | 22 | `Grupper.csv` |
| Gruppmedlemskap | 2157 | `Gruppmedlemskap.csv` |
| Villkorlig åtkomst | 12 | `Villkorlig_atkomst.csv` |
| Utbildningar | 946 | `Utbildningar.csv` |
| Ärenden | 260 | `Arenden.csv` |

## 1. Entra-konton med avsiktliga fel

`Entra_konton.csv` är en påhittad export från Entra ID med 310 konton: medarbetare, nyanställda, sys-adm-konton, gäster och tjänstekonton. Exporten innehåller **44 avsiktliga fel** jämfört med HR-datan, så att ett nytt IAM- eller HR-system kan testas mot ett känt facit. Facit finns i `Avvikelser_facit.csv`. Visa det inte för systemet som testas.

| Typ av avvikelse | Antal |
| --- | --- |
| Inaktivt konto | 8 |
| Enhet ej återlämnad | 7 |
| Chef saknas | 5 |
| Slutat men kontot är aktivt | 4 |
| Dubblettkonto | 3 |
| Licens på inaktiverat konto | 3 |
| Utgånget gästkonto är aktivt | 2 |
| Tjänstekonto saknar ägare | 2 |
| Lösenord som aldrig går ut | 2 |
| Adm-konto utan behov | 2 |
| Fel licens | 2 |
| Konto saknar HR-post | 2 |
| Gäst saknar värd | 1 |
| Namn skiljer sig från HR | 1 |

## 2. Avslut och rollbyten

Alla anställda har fått kolumnerna *Slutdatum*, *Avslutsorsak* och *Planerat rollbyte*. 15 personer slutar, varav 4 redan har slutat, och 6 byter roll i början av 2027. Det gör det möjligt att testa hela livscykeln: in, byte och ut.

### Avslut

| ID | Namn | Grupp | Slutdatum | Orsak |
| --- | --- | --- | --- | --- |
| P109 | Lena Holm | Bagagesystem | 2026-10-21 | Visstid upphör |
| V015 | Rafał Krawczyk | Säkerhetskontroll | 2026-10-22 | Visstid upphör |
| P105 | Burak Yilmaz | Bagagesystem | 2026-11-02 | Ny tjänst hos annan arbetsgivare |
| P018 | Oskar Sundqvist | Styrning och leverantörer | 2026-11-13 | Ny tjänst hos annan arbetsgivare |
| P022 | Camilla Björk | Servicedesk (1st line) | 2027-01-01 | Pension |
| V066 | Håkan Viklund | Markservice och ramp | 2027-01-12 | Egen uppsägning |
| P038 | Emre Çelik | Klient och arbetsplats | 2027-01-20 | Pension |
| P004 | Maria Norberg | IT-säkerhet | 2027-01-20 | Pension |
| V075 | Karolina Andersson | Teknik och fastighet | 2027-02-03 | Ny tjänst hos annan arbetsgivare |
| V088 | Ulla Viklund | Kommunikation | 2027-02-05 | Pension |
| P050 | Amra Kovačević | Teknisk support i terminal | 2027-02-11 | Visstid upphör |
| V084 | Cecilia Viklund | HR | 2027-02-21 | Visstid upphör |
| P148 | Jun Wang | Release | 2027-02-28 | Pension |
| P033 | Anna Holm | Servicedesk (1st line) | 2027-03-04 | Ny tjänst hos annan arbetsgivare |
| P080 | Karin Hedlund | Driftcentral 24/7 | 2027-03-08 | Egen uppsägning |

### Rollbyten

| ID | Namn | Nuvarande grupp | Rollbyte |
| --- | --- | --- | --- |
| P102 | Timo Heikkinen | Incheckning och gate | Till Arkitektur från 2027-02-12 |
| P058 | Karl Lindqvist | Nätverk och kommunikation | Till Identitet och behörighet från 2027-01-04 |
| P016 | Burak Aydin | Styrning och leverantörer | Till Bagagesystem från 2027-01-12 |
| P106 | Krzysztof Kowalski | Bagagesystem | Till Server, lagring och moln från 2027-01-30 |
| P060 | Sanjay Nair | Nätverk och kommunikation | Till Enhetsledning från 2027-01-16 |
| P104 | Mohamed Abdullahi | Bagagesystem | Till Ändring och CAB från 2027-01-09 |

## 3. Enheter

573 enheter: datorer och mobiler för anställda, beställda enheter för nyanställda och delade enheter för frontlinjepersonal (iPad i säkerhetskontroll och terminal, handdatorer på rampen och surfplattor i räddningstjänsten). Personal med F3-licens har ingen egen dator. Modellnamnen är exempel på vanliga enheter; serienummer är påhittade. Kolumnen *NAC-nivå* visar vilken nivå enheten får i [PortWarden NAC](../sakerhet/PortWarden_NAC.md). Kolumnen *NAC-nivå* visar vilken nivå enheten får i [PortWarden NAC](../sakerhet/PortWarden_NAC.md).

| Efterlevnad i Intune | Antal |
| --- | --- |
| Kompatibel | 388 |
| Beställd – levereras före start | 120 |
| Ej kompatibel | 44 |
| Ej synkad | 21 |

## 4. Grupper och villkorlig åtkomst

22 grupper i Entra ID, dynamiska och tilldelade, med 2157 medlemskap. Grupperna styr licenser, MFA-krav, VPN och plats. 12 regler för villkorlig åtkomst bygger på grupperna.

| Grupp | Typ | Regel eller underhåll | Beskrivning | Antal medlemmar |
| --- | --- | --- | --- | --- |
| SG-Alla-anstallda | Dynamisk | user.employeeType -eq "Anställd" | Alla anställda | 316 |
| SG-IT | Dynamisk | user.department -startsWith "IT" | IT-avdelningen, inklusive nyanställda | 108 |
| SG-Verksamhet | Dynamisk | user.employeeType -eq "Anställd" -and user.department -notStartsWith "IT" | Personal utanför IT | 208 |
| SG-Gaster | Dynamisk | user.userType -eq "Guest" | Alla gästkonton | 40 |
| SG-Licens-E5 | Dynamisk | user.extensionAttribute1 -eq "E5" | Tilldelar Microsoft 365 E5 (gruppbaserad licens) | 248 |
| SG-Licens-F3 | Dynamisk | user.extensionAttribute1 -eq "F3" | Tilldelar Microsoft 365 F3 (gruppbaserad licens) | 68 |
| SG-Licens-P1-Adm | Dynamisk | user.userPrincipalName -endsWith "@swedin.onmicro.flyg" -and user.userType -eq "Member" | Tilldelar Entra ID P1 till sys-adm-konton | 23 |
| SG-Adm-konton | Dynamisk | user.userPrincipalName -endsWith "@swedin.onmicro.flyg" -and user.userType -eq "Member" | Alla sys-adm-konton | 23 |
| SG-Har-adm-konto | Tilldelad | Underhålls av identitet och behörighet | Ordinarie konton för personer som också har ett sys-adm-konto | 23 |
| SG-MFA-FIDO2 | Tilldelad | Underhålls via Omada utifrån roll | Kräver FIDO2-säkerhetsnyckel | 134 |
| SG-MFA-Passkey | Tilldelad | Underhålls via Omada utifrån roll | Kräver nyckel (passkey) i Authenticator | 57 |
| SG-MFA-Authenticator | Tilldelad | Underhålls via Omada utifrån roll | Authenticator med nummermatchning | 125 |
| SG-VPN-Kontor | Tilldelad | Medlemskap via paketet PKG-T-VPN | VPN-profil Kontor | 106 |
| SG-VPN-Admin | Tilldelad | Medlemskap via paketet PKG-T-VPN-ADMIN | VPN-profil Admin | 29 |
| SG-Sakerhetsklass-2 | Tilldelad | Underhålls av säkerhetsenheten | Placerade i säkerhetsklass 2 | 16 |
| SG-Sakerhetsklass-3 | Tilldelad | Underhålls av säkerhetsenheten | Placerade i säkerhetsklass 3 | 187 |
| SG-Flygsida | Tilldelad | Underhålls via Omada utifrån roll | Arbetar på flygsidan | 101 |
| SG-Plats-Edsbyn | Dynamisk | user.officeLocation -eq "Edsbyn" | Placerade i Edsbyn | 262 |
| SG-Plats-Oregrund | Dynamisk | user.officeLocation -eq "Öregrund" | Placerade i Öregrund | 21 |
| SG-Plats-Bohus | Dynamisk | user.officeLocation -eq "Bohus" | Placerade i Bohus | 33 |
| SG-Onboarding | Dynamisk | user.employeeHireDate -ge (now - 90d) | Nyanställda de första 90 dagarna | 61 |
| SG-Offboarding | Tilldelad | Läggs till av HR-integrationen när slutdatum registreras | Anställda med registrerat slutdatum | 15 |

| ID | Regel | Gäller | Appar | Krav | Undantag | Läge |
| --- | --- | --- | --- | --- | --- | --- |
| CA001 | Kräv MFA för alla användare | Alla användare | Alla molnappar | Kräv MFA | Nödåtkomstkonton (2 st) | På |
| CA002 | Blockera äldre autentisering | Alla användare | Alla molnappar, klienter med äldre autentisering | Blockera | Inga | På |
| CA003 | Phishing-resistent MFA för sys-adm-konton | SG-Adm-konton | Alla molnappar | Kräv autentiseringsstyrka: phishing-resistent MFA (FIDO2 eller passkey) | Nödåtkomstkonton | På |
| CA004 | Sys-adm-konton bara från hoppserver | SG-Adm-konton | Azure-portalen, Entra-administration, Intune-administration | Tillåt bara från namngiven plats: PAM-hoppserver | Inga | På |
| CA005 | FIDO2 för flygsidans system | SG-Flygsida | Flygsystem med säkerhetsskydd (FLY002, FLY010, FLY011 med flera) | Kräv FIDO2-säkerhetsnyckel | Inga | På |
| CA006 | Kräv kompatibel enhet för E5-användare | SG-Licens-E5 | Office 365, ServiceNow, SaaS-tjänster | Kräv enhet som uppfyller Intune-krav | Gäster | På |
| CA007 | F3-användare bara från hanterade eller delade enheter | SG-Licens-F3 | Office 365, CrewSync, AeroForms | Kräv hanterad app (appskydd) eller kompatibel enhet | Inga | På |
| CA008 | Blockera inloggning utanför EU | Alla användare | Alla molnappar | Blockera om plats utanför EU/EES, utom med nyckel eller FIDO2 | SG-Gaster med godkänd hemorganisation | Endast rapport |
| CA009 | MFA för gäster | SG-Gaster | Alla molnappar | Kräv MFA; lita på MFA från godkända hemorganisationer (cross-tenant) | Inga | På |
| CA010 | Logga ut efter 10 timmar för VPN och adm | SG-VPN-Admin, SG-Adm-konton | Alla molnappar | Inloggningsfrekvens 10 timmar, ingen beständig session | Inga | På |
| CA011 | Risk: kräv lösenordsbyte vid hög användarrisk | Alla användare | Alla molnappar | Kräv MFA och lösenordsbyte vid hög användarrisk | Gäster | På |
| CA012 | Blockera offboardade användare | SG-Offboarding | Alla molnappar | Blockera från dagen efter slutdatum | Inga | På |

## 5. Utbildningar

946 utbildningsposter. Vilka kurser en person behöver beror på roll, säkerhetsklass och om hen arbetar på flygsidan.

| Kurs-ID | Kurs | Giltighet (månader) |
| --- | --- | --- |
| U01 | LIS – informationssäkerhet grund | 12 |
| U02 | Säkerhetsskydd | 24 |
| U03 | Luftfartsskydd – säkerhetsmedvetenhet | 24 |
| U04 | Körtillstånd flygsidan | 24 |
| U05 | Certifiering säkerhetskontrollant | 12 |
| U06 | Brand och räddning – repetition | 12 |
| U07 | Nätfiskeövning för IT | 12 |

| Status | Antal |
| --- | --- |
| Giltig | 534 |
| Utgången | 141 |
| Ej påbörjad | 107 |
| Bokad | 95 |
| Går ut inom 30 dagar | 38 |
| Ej genomförd | 31 |

## 6. Ärenden i ServiceNow

260 påhittade incidenter och beställningar från de senaste 90 dagarna, kopplade till personer och system. Ärendet tilldelas systemets ägande grupp och en handläggare i den gruppen. Flygplatssystem kan få prioritet 1.

| Status | Antal |
| --- | --- |
| Stängd | 188 |
| Löst | 57 |
| Pågår | 7 |
| Väntar på användare | 5 |
| Ny | 3 |

## 7. Kostnadsställe och anställningsform

Alla anställda har fått kolumnerna *Kostnadsställe* (KS-41xx för IT, KS-51xx för verksamheten), *Anställningsform* (tillsvidare, visstid, provanställning eller säsongsanställning), *Omfattning* (heltid eller deltid) och *Anställningsdatum*.

## Kolumner per fil

### `Entra_konton.csv`

| Kolumn | Beskrivning |
| --- | --- |
| UPN | Användarnamn i Entra ID |
| Visningsnamn | Namn som visas i Entra ID |
| Kontotyp | Typ av konto |
| Anställnings-ID | Koppling till personens ID |
| Avdelning/grupp | Avdelning eller grupp i Entra ID |
| Chef (UPN) | Chefens användarnamn i Entra ID |
| Status | Aktuell status |
| Skapad | Datum då kontot skapades |
| Senaste inloggning | Senaste inloggning |
| Licens | Microsoft 365-licens (E5 eller F3) |
| MFA registrerad | Om MFA är registrerad |
| Lösenord går aldrig ut | Om lösenordet är satt att aldrig gå ut |
| Ägare | Ägare av tjänstekontot |

### `Avvikelser_facit.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Avvikelse-ID | Avvikelsens ID i facit |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Konto eller UPN | Konto eller adress som avvikelsen gäller |
| Beskrivning | Kort beskrivning |
| Förväntad åtgärd | Vad systemet som testas ska föreslå |

### `Enheter.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Enhets-ID | Enhetens ID |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Modell | Enhetens modell |
| Serienummer | Fiktivt serienummer |
| Operativsystem | Operativsystem och version |
| Användare | Användare eller delad enhet |
| UPN | Användarnamn i Entra ID |
| Anställnings-ID | Koppling till personens ID |
| Efterlevnad | Status i Intune |
| NAC-nivå | Nivå i PortWarden NAC |
| Avvikelse | Avsiktligt fel för test, med förväntad åtgärd |
| Senaste synk | Senaste kontakt med Intune |
| Krypterad | Om enheten är krypterad |
| Hanteras av | Hanteringsverktyg |

### `Grupper.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Grupp | Grupp eller avdelning |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Regel eller underhåll | Regel för dynamisk grupp, eller hur gruppen underhålls |
| Beskrivning | Kort beskrivning |
| Antal medlemmar | Antal medlemmar |

### `Gruppmedlemskap.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Grupp | Grupp eller avdelning |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| Namn | För- och efternamn (fiktivt) |
| UPN | Användarnamn i Entra ID |
| Kontotyp | Typ av konto |

### `Villkorlig_atkomst.csv`

| Kolumn | Beskrivning |
| --- | --- |
| ID | Unikt ID (prefix anger typ: P = medarbetare IT, N = nyanställd, V = verksamhet, G = gäst, SYS/FLY/EXT/SAAS = system) |
| Regel | Regelns ID eller namn |
| Gäller | Grupper som regeln gäller |
| Appar | Appar som regeln gäller |
| Krav | Krav för nivån |
| Undantag | Undantag från regeln |
| Läge | På eller endast rapport |

### `Utbildningar.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Anställnings-ID | Koppling till personens ID |
| Namn | För- och efternamn (fiktivt) |
| E-post | E-postadress, förnamn.efternamn@swedin.flyg för anställda |
| Grupp/avdelning | Personens grupp eller avdelning |
| Kurs-ID | Kursens ID |
| Kurs | Kursens namn |
| Status | Aktuell status |
| Genomförd | Datum då kursen genomfördes |
| Giltig till | Sista dag kontot gäller |

### `Arenden.csv`

| Kolumn | Beskrivning |
| --- | --- |
| Nummer | Ärendenummer (INC eller RITM) |
| Typ | Typ av post (paket, konto, ärende eller liknande beroende på fil) |
| Kort beskrivning | Ärendets rubrik |
| System-ID | Systemets ID (SYS, FLY, EXT eller SAAS) |
| System | Systemets namn |
| Prioritet | Prioritet 1–4 |
| Status | Aktuell status |
| Anmälare | Person som anmälde |
| Anmälarens e-post | Anmälarens e-post |
| Plats | Flygplats |
| Tilldelad grupp | Grupp som äger ärendet |
| Handläggare | Handläggare i gruppen |
| Öppnad | Datum och tid då ärendet öppnades |
| Löst/stängd | Datum och tid då ärendet löstes |
| Större incident | Ja för prioritet 1 |

