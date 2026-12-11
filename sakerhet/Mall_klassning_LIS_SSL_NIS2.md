# Mall: klassning av applikationer enligt LIS, säkerhetsskyddslagen och NIS2

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

`Mall_klassning_LIS_SSL_NIS2.xlsx` är en matris där varje applikation eller system bedöms på tre sätt samtidigt:

- **LIS:** Informationsklassning av konfidentialitet, riktighet och tillgänglighet (K/R/T, 0–3), enligt MSB:s metodstöd.
- **SSL:** Säkerhetsskydd enligt säkerhetsskyddslagen (2018:585): om systemet berör säkerhetskänslig verksamhet, vilka säkerhetsskyddsklassificerade uppgifter det innehåller, om säkerhetsskyddsanalys och säkerhetsskyddsavtal finns och vilken säkerhetsklass administratörerna behöver.
- **NIS2:** Relevans enligt cybersäkerhetslagen (2025:1506), som genomför NIS2 i Sverige och trädde i kraft 15 januari 2026. Om systemet stöder den samhällsviktiga tjänsten flygplatsdrift, hur stor påverkan en incident får och om leverantörskedjan är kritisk.

Utifrån de tre bedömningarna räknar mallen fram en **samlad skyddsnivå** (Säkerhetsskydd, Hög, Förhöjd eller Bas) och minimikrav för inloggning, loggning, kontinuitet och incidentrapportering. Mallen är fiktiv testdata för SweDin Airports och ersätter inte en juridisk bedömning. Stäm av med säkerhetsskyddschefen och en jurist.

## Blad i mallen

| Blad | Innehåll |
| --- | --- |
| Beskrivning | Syfte, hur mallen fylls i, alla kolumner och regler för den samlade skyddsnivån |
| Matris | Tom matris med 200 rader, listor att välja från och formler |
| Exempel | Tio ifyllda system från SweDin Airports, till exempel AODB, passersystemet, PortWarden NAC och CrewSync |
| Listor | Värdena i rullgardinslistorna |

## Kolumner

| Grupp | Kolumner |
| --- | --- |
| Grunduppgifter | ID, applikation, systemägare, systemförvaltare, zon, information i systemet |
| LIS | K, R, T (0–3) och motivering |
| SSL | Berör säkerhetskänslig verksamhet, säkerhetsskyddsklassificerade uppgifter, säkerhetsskyddsanalys, säkerhetsklass, säkerhetsskyddsavtal |
| NIS2 | Stöder samhällsviktig tjänst, NIS2-relevans, påverkan vid incident, kritisk leverantörskedja |
| Räknas ut | Högsta LIS-nivå, KRT-värde, incidentrapportering, samlad skyddsnivå, minimikrav för inloggning, loggning och kontinuitet, nästa översyn |

## Samlad skyddsnivå

| Nivå | När | Minimikrav |
| --- | --- | --- |
| Säkerhetsskydd | Berör säkerhetskänslig verksamhet eller innehåller säkerhetsskyddsklassificerade uppgifter | FIDO2-nyckel och NAC-nivå 5, bara från egen zon; central loggning 12 månader med larm |
| Hög | Högsta LIS-nivå 3 eller NIS2-relevans Kritisk | Phishing-resistent MFA och kompatibel enhet; central loggning 12 månader med larm |
| Förhöjd | Högsta LIS-nivå 2 eller NIS2-relevans Stödjande | MFA med nummermatchning och kompatibel enhet; central loggning 6 månader |
| Bas | Övriga | MFA och standardloggning |

Kontinuitetskravet styrs av T: T3 betyder RTO högst 1 timme och övning två gånger per år, T2 högst 8 timmar, T1 högst 3 dagar.

Betydande incidenter i system som är relevanta för NIS2 ska rapporteras. NIS2 artikel 23 anger tidig varning inom 24 timmar, incidentanmälan inom 72 timmar och slutrapport inom en månad. Kontrollera aktuella föreskrifter från Myndigheten för civilt försvar och Transportstyrelsen.

## Källor

- [Säkerhetsskyddslag (2018:585)](https://www.riksdagen.se/sv/dokument-lagar/dokument/_sfs-2018-585)
- [Cybersäkerhet (NIS2) inom transportsektorn, Transportstyrelsen](https://www.transportstyrelsen.se/sv/om-oss/det-har-ar-transportstyrelsen/krisberedskap-och-sakerhet/cybersakerhet-nis2/)
- [MSBFS 2020:6, informationssäkerhet och klassning](https://lagen.nu/msbfs/2020:6)
