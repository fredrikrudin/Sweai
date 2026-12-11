# PortWarden NAC – nätverksåtkomst för SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

PortWarden NAC är ett påhittat system för nätverksåtkomstkontroll, i stil med Cisco ISE. Det avgör vilken nivå av åtkomst en enhet får när den ansluts till det trådbundna nätet eller till wifi, utifrån certifikat, efterlevnad i Intune, användarens grupper och MFA. PortWarden ersätter produktnamnet för SYS024 Nätverksåtkomstkontroll i systemregistret. Systemet ligger i zonen MGMT och förvaltas av gruppen Nätverk och kommunikation.

## Nivåer

Ju högre nivå, desto mer åtkomst och desto högre krav. Den säkraste nivån, 5, kräver att allt är uppfyllt: kompatibel enhet, användarcertifikat, datorcertifikat, 802.1X och MFA med FIDO2-säkerhetsnyckel (YubiKey).

| Nivå | Namn | Krav | Autentisering | MFA | Åtkomst | Typiska enheter |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Karantän | Okänd eller ej kompatibel enhet, eller misslyckad autentisering | Ingen, eller MAB utan träff | Ingen | Karantän-VLAN 999: bara Intune, Windows Update och portal för åtgärd | Alla enheter som inte uppfyller kraven |
| 1 | Gäst | Gästportal med sponsorgodkännande eller registrering med SMS-kod | Webbportal | Ingen | GUEST: bara internet, 20 Mbit/s, 12 timmar | Gäster, resenärer, privata enheter |
| 2 | Profilerad enhet | MAC-adress (MAB) och profilering mot godkänd vitlista | MAB + profilering | Nej | IOT eller OT/OP-VLAN, bara mot sin egen server (dACL) | Skrivare, displayer, sensorer, kameror, styrsystem |
| 3 | Hanterad enhet | 802.1X med EAP-TLS och enhets- eller datorcertifikat från Intune | 802.1X + datorcertifikat | Nej | CLIENT grund eller MOBIL: internet, Microsoft 365 och ServiceNow | Tjänstemobiler, delade enheter, incheckningsdiskar |
| 4 | Användare och enhet | 802.1X med EAP-TEAP: datorcertifikat och användarcertifikat, samt enhet som uppfyller Intune-krav | 802.1X + datorcertifikat + användarcertifikat + kompatibel enhet | Nej (MFA sker i molnet) | CLIENT full: SERVER, och OP för den som har OP-roll | Anställdas datorer |
| 5 | Privilegierad | Allt i nivå 4 plus MFA med FIDO2-säkerhetsnyckel (YubiKey) vid nätverksinloggning | 802.1X + datorcertifikat + användarcertifikat + kompatibel enhet + MFA (YubiKey) | Ja, FIDO2-nyckel | MGMT och OT-administration via CyberArk-hoppserver | Sys-adm-konton på administratörsdatorer (PAW) |

## Hur nivå 5 fungerar

1. **802.1X:** Datorn ansluter till porten eller wifi, och switchen kräver autentisering innan någon trafik släpps igenom.
2. **Datorcertifikat:** Datorn visar sitt certifikat från Intune (EAP-TEAP, första steget). Det bevisar att det är en dator som ägs av SweDin Airports.
3. **Användarcertifikat:** Användarens certifikat skickas i samma session (EAP-TEAP, andra steget). Det bevisar vem som är inloggad.
4. **Kompatibel enhet:** PortWarden frågar Intune om datorn uppfyller kraven, till exempel kryptering, uppdateringar och skydd mot skadlig kod.
5. **MFA med YubiKey:** Användaren bekräftar med sin FIDO2-nyckel. Utan nyckeln stannar datorn på nivå 4.
6. **Resultat:** Datorn hamnar i VLAN 50 (MGMT) med en åtkomstlista som bara släpper fram CyberArk-hoppservern. Allt loggas till Splunk och Sentinel.

## Regler

Reglerna prövas uppifrån och ned. Den första som matchar gäller.

| Regel | Namn | Villkor | NAC-nivå | Resultat | Kommentar |
| --- | --- | --- | --- | --- | --- |
| NAC-01 | Privilegierad åtkomst | Kompatibel enhet OCH datorcertifikat OCH användarcertifikat OCH medlem i SG-Adm-konton OCH FIDO2-MFA godkänd | 5 | VLAN 50 (MGMT), dACL: bara hoppserver | Logga allt till Splunk och Sentinel |
| NAC-02 | Anställd dator, OP-roll | Kompatibel enhet OCH datorcertifikat OCH användarcertifikat OCH medlem i SG-Flygsida eller OP-grupp | 4 | VLAN 210 (CLIENT-OP), dACL: SERVER + OP | Omautentisering var 8:e timme |
| NAC-03 | Anställd dator | Kompatibel enhet OCH datorcertifikat OCH användarcertifikat | 4 | VLAN 200 (CLIENT), dACL: SERVER | Omautentisering var 8:e timme |
| NAC-04 | Dator utan användare | Datorcertifikat men inget användarcertifikat (före inloggning) | 3 | VLAN 200, dACL: bara AD, Intune och uppdateringar | Byter till nivå 4 när användaren loggar in |
| NAC-05 | Tjänstemobil och handdator | Enhetscertifikat från Intune OCH kompatibel enhet | 3 | VLAN 300 (MOBIL) | Handdatorer i markservice får även OP (turnaround, avisning) |
| NAC-06 | Incheckningsdisk och kiosk | Datorcertifikat utfärdat till OP-enheter | 3 | VLAN 510 (OP-incheckning) | Bara mot CUPPS och självincheckning |
| NAC-07 | OT-enhet | MAB OCH profil matchar OT-vitlista OCH porten finns i OT-portlistan | 2 | VLAN 600–649 (OT) per system | Larm om profilen ändras eller enheten flyttar port |
| NAC-08 | IoT-enhet | MAB OCH profil matchar IoT-vitlista | 2 | VLAN 700–749 (IOT) per typ | Bara mot egen server; inget internet utom godkänd molntjänst |
| NAC-09 | Gäst | Registrerad via gästportal | 1 | VLAN 900 (GUEST) | Session högst 12 timmar |
| NAC-10 | Ej kompatibel enhet | Certifikat OK men enheten uppfyller inte Intune-krav | 0 | VLAN 999 (karantän) | Användaren ser åtgärdsportal |
| NAC-11 | Okänd enhet | Ingen regel matchar | 0 | VLAN 999 (karantän) | Larm till SOC om porten ligger i OT- eller OP-zon |

## Enheternas nivå

Alla 573 enheter i `testdata/Enheter.csv` har fått kolumnen *NAC-nivå*.

| NAC-nivå | Antal enheter |
| --- | --- |
| 0 – Karantän | 65 |
| 3 – Hanterad enhet | 229 |
| 4 – Användare och enhet | 148 |
| 5 – Privilegierad | 11 |
| Ej ansluten | 120 |

## Nätverksenheter

`Natverksenheter.csv` innehåller 118 påhittade enheter i IoT-, OT- och OP-zonerna på de tre flygplatserna, till exempel FIDS-skärmar, skrivare, IP-kameror, dörrcentraler, styrsystem för bagage och banbelysning, incheckningsdiskar och kiosker.

| Zon | Antal |
| --- | --- |
| IOT | 43 |
| OT | 43 |
| OP | 32 |

### Avsiktliga fel för test

| Enhets-ID | Typ | Plats | Zon | Avvikelse och förväntad åtgärd |
| --- | --- | --- | --- | --- |
| NE008 | FIDS-skärm | Edsbyn | IOT | Profil ändrad: FIDS-skärm svarar nu som Windows-dator (möjlig förfalskad MAC-adress). Förväntad åtgärd: Karantän och utredning |
| NE017 | FIDS-skärm | Bohus | IOT | Standardlösenord: Nätverksskrivare med standardlösenord på administrationsgränssnittet. Förväntad åtgärd: Byt lösenord, kontrollera alla av samma modell |
| NE057 | IP-kamera | Bohus | OT | Okänd profil i OT-zon: Okänd enhet ansluten till port i OT-nätet för bagageanläggningen. Förväntad åtgärd: Karantän och larm till SOC |
| NE061 | Dörrcentral passer | Edsbyn | OT | Föråldrad firmware: IP-kamera med känd sårbarhet i firmware. Förväntad åtgärd: Uppdatera via leverantör, isolera tills vidare |
| NE095 | Incheckningsdisk | Bohus | OP | Fel VLAN: Boardingkortsläsare hamnar i IOT-VLAN i stället för OP. Förväntad åtgärd: Rätta profil och regel |
