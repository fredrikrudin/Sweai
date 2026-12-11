# Befattningsbeskrivning – Servicedesktekniker, SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

2026-12-08

## Om rollen

Servicedesktekniker är den första kontaktvägen till IT för alla medarbetare på SweDin Airports flygplatser i Edsbyn, Öregrund och Bohus. Rollen löser ärenden eller skickar dem vidare dygnet runt, eftersom Edsbyn har chartertrafik hela dygnet. Bolaget är påhittat och beskrivningen är testdata för införande av nya system inom flyget.

| Uppgift | Värde |
| --- | --- |
| Enhet | Användarservice |
| Grupp | Servicedesk (1st line), 15 medarbetare |
| Närmaste chef | Maria Lundgren (maria.lundgren@swedin.flyg), gruppchef |
| Enhetschef | Deepa Patel (deepa.patel@swedin.flyg) |
| Arbetstid | Schema med dag-, kvälls- och helgpass |
| Placering | Huvudkontoret i Edsbyn, med möjlighet till distansarbete; vissa pass på plats i terminalen |

## Ansvar och arbetsuppgifter

- Ta emot ärenden via telefon, chatt och ServiceNow, och registrera dem enligt incidentprocessen.
- Lösa vanliga ärenden direkt: inloggning, lösenord och MFA, klientproblem, skrivare och programvara.
- Prioritera ärenden efter påverkan på driften och eskalera till rätt resolvergrupp, till exempel Flygplatssystem eller Driftcentral 24/7.
- Hjälpa användare via fjärrsupport och använda kunskapsbasen.
- Uppdatera kunskapsartiklar när en ny lösning hittas.
- Delta i störningshantering: informera användare och registrera relaterade ärenden.

## Befogenheter och gränser

Rollen får:

- återställa lösenord och MFA efter att ha kontrollerat användarens identitet enligt rutin
- ansluta till användares datorer via fjärrsupport när användaren har godkänt det
- sätta prioritet 1–4 på ärenden och starta störningsprocessen vid misstanke om större påverkan.

Rollen får *inte*:

- dela ut eller attestera behörigheter, eftersom det görs i IGA med chefsattest
- ändra konfiguration i flygplatssystem eller i nätverket
- hämta ut eller lämna vidare personuppgifter ur ärenden utanför ärendets syfte.

## Behörigheter

Rollen behöver 15 behörigheter: 10 grundbehörigheter som alla i IT får och 5 som är specifika för servicedesk. Alla är på plats inom 3 arbetsdagar om de beställs dag 1, och ingen av dem kräver säkerhetsprövning.

| System | Behörighetsroll | Typ | Beställs via | Ledtid (dagar) |
| --- | --- | --- | --- | --- |
| Katalogtjänst och identitet (Entra ID) | Helpdeskadministratör | Rollbehörighet | Omada med chefsattest | 3 |
| Active Directory | Kontooperatör | Rollbehörighet | Omada med chefsattest | 3 |
| Klienthantering (Intune) | Helpdeskoperatör | Rollbehörighet | Omada med chefsattest | 3 |
| Fjärrsupport (BeyondTrust) | Supporttekniker | Rollbehörighet | Omada med chefsattest | 2 |
| Konfigurationsdatabas (ServiceNow CMDB) | Läsbehörighet | Rollbehörighet | ServiceNow-beställning | 2 |
| Dokumentation och wiki (Confluence) | Läsare | Grundbehörighet | ServiceNow-beställning | 1 |
| Ärendehantering ITSM (ServiceNow) | Agent (ITIL) | Grundbehörighet | Automatiskt vid anställning | 0 |
| E-post, Teams, intranät, fillagring | Användare och läsare | Grundbehörighet | Automatiskt vid anställning | 0 |
| Entra ID, IGA, HR-system, tidrapportering | Användare, beställare och medarbetare | Grundbehörighet | Automatiskt vid anställning | 0 |

Fullständig lista finns på fliken Behörighet per roll i kalkylarket.

## Informationssäkerhet enligt LIS

Rollen har läs- eller skrivbehörighet i två system med högsta klassning, Entra ID och Active Directory (båda K3-R3-T3). Därför ställer rollen högre krav än en vanlig användare.

| System | KRT enligt LIS | Varför det spelar roll för rollen |
| --- | --- | --- |
| Katalogtjänst och identitet (Entra ID) | K3-R3-T3 | Ett lösenord som återställs till fel person ger åtkomst till alla system |
| Active Directory | K3-R3-T3 | Kontooperatörer kan låsa upp och ändra konton |
| Klienthantering (Intune) | K2-R3-T2 | Rollen kan utföra åtgärder på enheter, till exempel att radera innehållet |
| Ärendehantering ITSM | K2-R2-T3 | Ärenden kan innehålla personuppgifter |
| Fjärrsupport | K2-R2-T2 | Rollen ser användarens skärm och filer |

Rollen ansvarar för att:

- alltid kontrollera identiteten före lösenordsåterställning, enligt rutinen för social manipulation
- rapportera misstänkta säkerhetsincidenter till IT-säkerhet direkt
- genomföra LIS-utbildningen i informationssäkerhet inom den första veckan och sedan varje år.

## Kompetenskrav

| Krav | Meriterande |
| --- | --- |
| Gymnasieexamen eller motsvarande med IT-inriktning | Eftergymnasial IT-utbildning, till exempel IT-support från YH |
| Minst 1 års erfarenhet av IT-support | ITIL 4 Foundation |
| God kunskap om Windows och Microsoft 365 | Erfarenhet av ServiceNow eller Intune |
| Mycket god svenska och god engelska i tal och skrift | Erfarenhet från flygplats, transport eller annan samhällsviktig verksamhet |
| Godkänd bakgrundskontroll enligt LIS | Microsoft-certifiering, till exempel MD-102 |

Som person är du pedagogisk och lugn i stressade situationer, och du tar ansvar för att ärendet faktiskt blir löst.

## Väg till startbanan

En ny servicedesktekniker är redo för egna ärenden efter ungefär två veckor. Startbanan är nådd när tre villkor är uppfyllda: alla 15 behörigheter är på plats, LIS-utbildningen är klar och minst tio ärenden har lösts tillsammans med en kollega.

1. **Före dag 1:** Chefen beställer rollbehörigheterna i IGA och bokar en fadder i gruppen.
2. **Dag 1:** Grundbehörigheterna finns automatiskt. Den nyanställda får välkomstsamtal, dator och genomgång av organisationen.
3. **Dag 2–3:** LIS-utbildning och rutinen för identitetskontroll. Rollbehörigheterna blir klara.
4. **Vecka 1:** Medlyssning i telefon och chatt, och genomgång av de 20 vanligaste ärendetyperna i kunskapsbasen.
5. **Vecka 2:** Egna ärenden med fadder bredvid. Introduktion till flygplatssystemen och eskaleringsvägarna.
6. **Startbanan:** Avstämning med chefen, och sedan eget pass i schemat.

Om behörigheterna beställs först dag 1 förskjuts allt ovan med 2–3 arbetsdagar. Det är exakt det glappet som onboardingagenten 007 ska stänga.
