# Distansarbete och VPN – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Den som arbetar hemifrån använder VPN-klienten **SweDin Connect** för att nå interna system. Rutinen, klienten och adresserna är påhittade och är testdata för införande av nya system inom flyget. Adresserna använder den påhittade domänen `swedin.flyg` och leder aldrig någonstans.

**Kortversion:** Chefen beställer paketet PKG-T-VPN i Omada. Klienten installeras automatiskt på din dator via Intune inom ett dygn. Du ansluter med ditt vanliga konto och MFA. E-post, Teams och andra molntjänster fungerar utan VPN.

## Vem får arbeta hemifrån?

| Grupp | Distansarbete | VPN-profil |
| --- | --- | --- |
| Utveckling, integration, data och AI, arkitektur, IT-servicestyrning, styrning och leverantörer, ekonomi- och HR-system, IT-säkerhet, servicedesk, mobila enheter | Upp till 4 dagar i veckan, efter överenskommelse med chefen | **Kontor** |
| Klient och arbetsplats, server, lagring och moln, identitet och behörighet, nätverk och kommunikation | Upp till 4 dagar i veckan; jour och fältarbete på plats | **Admin** |
| Teknisk support i terminal, bagagesystem, incheckning och gate, passer- och säkerhetssystem, driftcentral 24/7 | Nej, arbetet kräver närvaro på flygplatsen | Ingen |

Vem som arbetar hemifrån framgår av kolumnerna *Distansarbete* och *VPN-profil* i listorna över [nyanställda](../nyanstallda/README.md) och medarbetare.

## VPN-profiler

| Profil | Paket | Ger åtkomst till | Krav |
| --- | --- | --- | --- |
| Kontor | PKG-T-VPN | Intranät, wiki, filservrar, ServiceNow-integrationer och interna verksamhetssystem | Tjänstedator hanterad i Intune, Authenticator-MFA |
| Admin | PKG-T-VPN + PKG-T-VPN-ADMIN | Administrationsgränssnitt via hoppserver i CyberArk (PAM) | Allt ovan, plus FIDO2-säkerhetsnyckel och adminkonto |

**Får aldrig nås hemifrån**, oavsett profil: passersystem, videoövervakning, flygfältsbelysning, styrsystem för bagage, ledningscentralen (APOC) och andra system med säkerhetsskydd enligt LIS. De kan bara nås från flygplatsernas egna nät.

## Steg för steg

### Före start (chefen)

1. Kom överens med den nyanställda om distansarbete och anteckna det i HR-systemet.
2. Beställ **PKG-T-VPN** i Omada: https://omada.swedin.flyg/paket/PKG-T-VPN. För administratörer beställs även **PKG-T-VPN-ADMIN**, **PKG-T-ADMIN** och en FIDO2-nyckel.
3. Attesten tar normalt en arbetsdag och Admin-profilen tre arbetsdagar.

### Första gången (den nyanställda)

1. Registrera MFA först, enligt [MFA för nyanställda](../mfa/MFA_onboarding.md). VPN fungerar inte utan MFA.
2. Starta datorn på kontoret första dagen och låt den vara ansluten minst en timme. Intune installerar då **SweDin Connect** och VPN-profilen automatiskt.
3. Kontrollera att **SweDin Connect** finns i aktivitetsfältet. Om den saknas: öppna **Företagsportalen** och installera den därifrån.
4. Hemma: klicka på **SweDin Connect → Anslut**, logga in med ditt konto och godkänn i Authenticator. Med Admin-profilen rör du vid FIDO2-nyckeln i stället.
5. Testa genom att öppna https://intranat.swedin.flyg/it/ny-pa-it. Sidan visar *Ansluten via VPN* högst upp.

## Regler för hemarbete

- Använd bara tjänstedatorn. Privata datorer kan inte ansluta, eftersom VPN kräver en dator som hanteras i Intune.
- Anslut aldrig via öppna wifi-nät utan VPN. Hemmanätet ska ha lösenord och uppdaterad router.
- Lås skärmen när du lämnar datorn, även hemma.
- Information med klassning K3 enligt LIS får inte skrivas ut hemma.
- VPN kopplas ner automatiskt efter 10 timmar och efter 30 minuter utan aktivitet.

## Felsökning

| Problem | Gör så här |
| --- | --- |
| SweDin Connect saknas | Öppna Företagsportalen och installera klienten, eller anslut datorn på kontoret en timme |
| "Enheten uppfyller inte kraven" | Datorn saknar uppdateringar. Starta om och kör Windows Update, vänta 30 minuter och försök igen |
| Ingen MFA-förfrågan kommer | Kontrollera att Authenticator är registrerad på https://mfa.swedin.flyg |
| Admin-profilen nekar inloggning | Kontrollera att FIDO2-nyckeln är registrerad och att PKG-T-VPN-ADMIN är attesterat |
| Allt annat | Servicedesk, anknytning 100 eller servicedesk@swedin.flyg, dygnet runt |

## Länkar

- Beställ VPN: https://omada.swedin.flyg/paket/PKG-T-VPN
- Beställ Admin-VPN: https://omada.swedin.flyg/paket/PKG-T-VPN-ADMIN
- Status för VPN-tjänsten: https://status.swedin.flyg/vpn
- Riktlinjer för distansarbete: https://intranat.swedin.flyg/distansarbete
