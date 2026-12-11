# Agentbeskrivning – 007

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

| Agent | Datum | Användningsfall |
| --- | --- | --- |
| 007 | 2026-12-08 | Onboarding på IT hos SweDin Airports, fram till startbanan |

Beskrivningen bygger på testdatan i det här projektet.

## Trigger

**Vad startar agenten?** En ny medarbetare på IT öppnar 007 i Teams och anger namn eller ID. 007 slår upp grupp, flygplats, chef och startdatum i listan över nyanställda, som är fiktiv. En chef kan på samma sätt öppna 007 och se sina nyanställdas status. I verklig drift skulle identiteten komma från Entra ID.

- [x] Vi vet exakt vad som startar agenten
- [x] Vi vet när agenten ska aktiveras: från dag 1 och fram till startbanan

## Kunskapskällor

**Vilken information behöver agenten?**

- Behörighet per roll: grund- och rollbehörigheter med beställningsväg och ledtid
- Systemregister: 59 system med ägare, systemförvaltare och klassning enligt LIS
- Systemdokumentation för fem centrala system
- Befattningsbeskrivningar (i dag bara för servicedesktekniker)
- Flygplatser: IT på plats, passerkort och trafiktider för de tre flygplatserna

Alla systemägare och systemförvaltare sitter på huvudkontoret i Edsbyn och nås via Teams.

- [x] Vi vet vilka informationskällor agenten behöver
- [x] Vi vet var informationen finns
- [x] Vi vet vem som äger informationen

## Nytta

**Vilket resultat ska agenten leverera?** En checklista per roll och flygplats, sorterad så att det som har längst ledtid kommer först. Svar på frågor om system och vem man frågar, dygnet runt. Det leder till kortare tid till startbanan och färre avbrott för kollegorna.

**Vad agenten inte ska göra:** dela ut behörigheter, hantera HR-frågor, fråga efter personnummer eller lämna ut uppgifter om system med säkerhetsskydd.

- [x] Vi vet vad agenten ska leverera
- [x] Vi vet vilket problem den löser: nyanställda väntar på behörigheter och vet inte vem de ska fråga
- [x] Vi vet vad agenten inte ska göra

## Kunskapsluckor

**Vad saknas innan agenten kan byggas?**

- Det finns bara en befattningsbeskrivning, för servicedesk, så startbanan är odefinierad för 22 av 23 grupper.
- Rollprofiler i IGA saknas för 6 av 23 grupper.
- Säkerhetsprövning tar 15–20 dagar för flygplatssystem (bagage, AODB, passer).
- Passerkort beställs i en separat process utanför IGA, och processen skiljer sig mellan flygplatserna.
- Ärendehistoriken innehåller personuppgifter i fritext och kan inte användas som källa ännu.

**Risker:** felaktiga svar från inaktuella dokument, och att säkerhetsskyddad information hamnar i en källa.

- [x] Alla kända luckor är dokumenterade
- [x] Vi har identifierat risker och osäkerheter

> Den viktigaste insikten: 007 kan inte korta säkerhetsprövningen, men den kan se till att beställningen görs dag 1 i stället för vecka 2. Och agenten visar själv var dokumentationen saknas.
