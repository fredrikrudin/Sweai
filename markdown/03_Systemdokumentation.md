# Systemdokumentation – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

2026-12-08

## Om dokumentet

Dokumentet beskriver informationssäkerheten för IT-systemen hos **SweDin Airports**. Det är ett påhittat bolag med huvudkontor i Edsbyn, som driver flygplatserna i Edsbyn, Öregrund och Bohus. Dokumentet är testdata för införande av nya system inom flyget. Organisation, personer, klassningar och ledtider är fiktiva, och produktnamnen visar bara exempel på typiska verktyg.

- **Struktur:** Dokumentationen följer ISO/IEC 27001:2022. Varje system kopplas till kontroller i Annex A, som beskrivs närmare i ISO/IEC 27002:2022. Myndigheten för civilt försvar rekommenderar själv de två standarderna som stöd för cybersäkerhetsarbetet ([MCF, remissversion 2026](https://www.mcf.se/contentassets/2f9334a18345476ebbd422be1f9d1218/mcf-2026-04554-remissversion-sakerhetsatgarder-och-utbildning.pdf)).
- **Klassning:** Klassningen görs enligt LIS, organisationens ledningssystem för informationssäkerhet. LIS bygger på MSB:s metodstöd för systematiskt informationssäkerhetsarbete. Sedan 2026 förvaltas det av Myndigheten för civilt försvar, MCF ([SU om MCF:s metodstöd](https://medarbetare.su.se/en/support-and-service/safety-and-crisis-management/information-security/information-classification)).
- **Avgränsning:** Uppgifter som omfattas av säkerhetsskydd hanteras enligt säkerhetsskyddslagstiftningen och klassas inte med den här modellen. Där står bara *Säkerhetsskydd – se separat skyddsanalys*.
- **Källor:** Systemförvaltare och ägande grupper hämtas från kalkylarket med medarbetare och systemregister.

## Klassning enligt LIS

I LIS klassas varje system i tre aspekter, konfidentialitet (K), riktighet (R) och tillgänglighet (T), på en skala från 0 till 3. Nivån säger hur allvarlig konsekvensen blir om skyddet brister. Det är arbetssättet som MSB:s föreskrifter beskriver ([MSBFS 2020:6](https://lagen.nu/msbfs/2020:6)). Den fyrgradiga skalan är vanlig hos organisationer som bygger på MSB:s workshopmaterial ([exempel från Högskolan Dalarna](https://www.du.se/globalassets/medarbetarwebb/stod-och-service/informationsforvaltning-juridik-och-dataskydd/klassningsmatris-hda.pdf)).

| Nivå | Konsekvens | Konfidentialitet (K) | Riktighet (R) | Tillgänglighet (T) |
| --- | --- | --- | --- | --- |
| 0 | Ingen eller försumbar | Öppen information, till exempel publika avgångstider | Fel märks inte och rättas utan påverkan | Avbrott i en vecka eller mer märks knappt |
| 1 | Låg eller måttlig | Intern information som ger måttlig skada om den sprids | Fel ger merarbete men ingen störning för passagerare | Avbrott på 1–2 arbetsdagar går att hantera manuellt |
| 2 | Betydande | Känslig information, till exempel personuppgifter eller avtal | Fel ger förseningar, ekonomisk förlust eller felaktiga beslut | Avbrott på några timmar stör driften av flygplatsen |
| 3 | Allvarlig | Mycket känslig information, till exempel administratörsbehörigheter eller sårbarheter | Fel kan leda till fara för säkerheten eller stopp i flygtrafiken | Avbrott på minuter stoppar passagerar- eller bagageflödet |

Fyra regler gäller för klassningen:

- Systemets KRT-värde skrivs som till exempel K2-R3-T3. Den mest känsliga informationen i systemet styr värdet.
- Om någon aspekt hamnar på nivå 2 eller 3 krävs en risk- och sårbarhetsanalys.
- Klassningen omprövas varje år och vid större förändringar.
- Informationsägaren fastställer klassningen, och systemförvaltaren genomför den.

## Sammanställning av klassningen

Av de 59 systemen har 36 minst en aspekt på nivå 3, och 57 kräver därmed en risk- och sårbarhetsanalys enligt LIS. Varje systems KRT-värde och motivering finns i kalkylarket, på fliken Systemregister.

| Nivå | Konfidentialitet (K) | Riktighet (R) | Tillgänglighet (T) | Högsta nivå i systemet |
| --- | --- | --- | --- | --- |
| 3 | 12 | 28 | 23 | 36 |
| 2 | 37 | 25 | 15 | 21 |
| 1 | 9 | 6 | 21 | 2 |
| 0 | 1 | 0 | 0 | 0 |

Riktigheten väger tyngst. Det beror på att fel data i flygplatssystemen, till exempel fel gate eller fel bagagematchning, får direkta följder i driften. Konfidentialiteten ligger högst för identitet, nätverk, säkerhetskopior och passersystem.

## SYS009 Behörighetshantering (IGA)

Omada Identity styr vem som får vilken behörighet i alla system. Det är därför navet i onboardingen. Klassning enligt LIS: **K2-R3-T2**.

| Uppgift | Värde |
| --- | --- |
| Produkt | Omada Identity |
| Systemägare | Dariush Farahani (dariush.farahani@swedin.flyg), enhetschef Infrastruktur och drift |
| Systemförvaltare | Daniel Engström (daniel.engstrom@swedin.flyg), Identitet och behörighet |
| Information | Användarkonton, rollprofiler, beställningar och attester |
| Behörighetsroller | Beställare, Attestant, Behörighetsadministratör |
| Kontinuitet | Max 8 timmars avbrott (RTO), max 4 timmars dataförlust (RPO) |

**Motivering:** Riktigheten är kritisk (R3), eftersom en felaktig rollprofil ger obehöriga åtkomst till många system samtidigt. Ett avbrott fördröjer nya behörigheter men stoppar inte driften (T2).

| Annex A-kontroll | Åtgärd |
| --- | --- |
| 5.15 Åtkomststyrning | Behörigheter tilldelas via rollprofiler per grupp |
| 5.16 Identitetshantering | Konton skapas automatiskt från HR-systemet och tas bort när anställningen upphör |
| 5.18 Åtkomsträttigheter | Chefen attesterar varje beställning, och behörigheterna gås igenom två gånger per år |
| 8.2 Privilegierade åtkomsträttigheter | Administratörsroller kräver extra attest av säkerhetschefen |
| 8.15 Loggning | Alla beställningar och ändringar loggas till loggplattformen |

**Kända luckor:** Rollprofiler saknas för 6 av 23 grupper. De gruppernas behörigheter beställs därför en och en, vilket förlänger onboardingen.

## SYS015 Ärendehantering ITSM

ServiceNow ITSM är där alla incidenter, beställningar och problem registreras, och IT-avdelningen arbetar i det dygnet runt. Klassning enligt LIS: **K2-R2-T3**.

| Uppgift | Värde |
| --- | --- |
| Produkt | ServiceNow ITSM (molntjänst) |
| Systemägare | Jonas Dahl (jonas.dahl@swedin.flyg), enhetschef IT-servicestyrning |
| Systemförvaltare | Pim Tran (pim.tran@swedin.flyg), Incident och problem |
| Information | Ärenden, kommunikation med användare, kopplingar till konfigurationsdatabasen |
| Behörighetsroller | Självservice, Agent (ITIL), Processägare, Administratör |
| Kontinuitet | Max 1 timmes avbrott (RTO), max 15 minuters dataförlust (RPO) |

**Motivering:** Om systemet ligger nere kan driftstörningar inte samordnas, och det påverkar alla tre flygplatserna inom minuter. Edsbyn har trafik dygnet runt (T3). Ärenden kan innehålla personuppgifter och tekniska detaljer om sårbarheter (K2).

| Annex A-kontroll | Åtgärd |
| --- | --- |
| 5.23 Informationssäkerhet vid molntjänster | Leverantörens certifiering och var datan lagras granskas varje år |
| 5.24 Planering av incidenthantering | Incidentprocessen med prioriteringar och eskaleringsvägar är dokumenterad |
| 5.30 IKT-beredskap för kontinuitet | En manuell rutin på papper och i Teams används vid avbrott och övas två gånger per år |
| 5.34 Integritet och skydd av personuppgifter | Personuppgifter i stängda ärenden gallras efter 24 månader |

**Kända luckor:** Ingen rutin finns för att ta bort personuppgifter ur fritextfält. Det måste lösas innan ärendehistoriken kan användas som källa för en AI-agent.

## SYS011 Klienthantering (Intune)

Microsoft Intune styr konfiguration, uppdateringar och säkerhetsinställningar på alla datorer i verksamheten. Klassning enligt LIS: **K2-R3-T2**.

| Uppgift | Värde |
| --- | --- |
| Produkt | Microsoft Intune (molntjänst) |
| Systemägare | Deepa Patel (deepa.patel@swedin.flyg), enhetschef Användarservice |
| Systemförvaltare | Frida Hedlund (frida.hedlund@swedin.flyg), Klient och arbetsplats |
| Information | Enhetsinventering, konfigurationsprofiler, regler för efterlevnad, skript |
| Behörighetsroller | Läsbehörighet, Helpdeskoperatör, Intune-administratör |
| Kontinuitet | Max 24 timmars avbrott (RTO), konfigurationen säkerhetskopieras varje dygn (RPO 24 timmar) |

**Motivering:** En felaktig profil eller ett skadligt skript når alla datorer på en gång, också de i terminalen (R3). Datorerna fortsätter att fungera under ett avbrott (T2).

| Annex A-kontroll | Åtgärd |
| --- | --- |
| 8.1 Användares slutpunktsenheter | Kryptering, skärmlås och skydd mot skadlig kod krävs av alla enheter |
| 8.9 Konfigurationshantering | Profiler versionshanteras och testas på en pilotgrupp innan de rullas ut |
| 8.32 Ändringshantering | Större utrullningar går via ändringsprocessen och CAB |
| 8.2 Privilegierade åtkomsträttigheter | Administratörer använder separata konton via PAM |

**Kända luckor:** Det saknas granskning av vem som laddar upp skript, och vissa äldre klienter hanteras fortfarande i Configuration Manager.

## SYS050 Flygplatsdatabas (AODB)

AODB är navet för all flyginformation och skickar data vidare till skyltning, resursplanering, incheckning och bagage. Klassning enligt LIS: **K2-R3-T3**. Delar av systemet omfattas av säkerhetsskydd, och de delarna beskrivs i en separat skyddsanalys.

| Uppgift | Värde |
| --- | --- |
| Produkt | Amadeus Airport Operational Database |
| Systemägare | Elin Åkesson (elin.akesson@swedin.flyg), enhetschef Flygplatssystem |
| Systemförvaltare | Gustav Westerlund (gustav.westerlund@swedin.flyg), Flyginformation och skyltning |
| Information | Flygplan, ankomst- och avgångstider, gate och uppställningsplatser, flygbolagsdata |
| Behörighetsroller | Läsbehörighet, Operativ användare, Systemadministratör |
| Kontinuitet | Max 15 minuters avbrott (RTO), ingen dataförlust (RPO 0, synkron spegling) |

**Motivering:** Felaktig flyginformation sprids direkt till skyltar och flygbolag och ger förseningar (R3). Ett avbrott stoppar resursplaneringen inom minuter (T3).

| Annex A-kontroll | Åtgärd |
| --- | --- |
| 5.30 IKT-beredskap för kontinuitet | Speglad driftmiljö på två platser; växling övas varje kvartal |
| 6.1 Bakgrundskontroll | Administratörer genomgår säkerhetsprövning innan de får behörighet |
| 5.19 Informationssäkerhet i leverantörsrelationer | Leverantörens fjärråtkomst sker via PAM och bara efter godkännande |
| 8.16 Övervakning | Dataflöden och svarstider övervakas av driftcentralen dygnet runt |
| 8.32 Ändringshantering | Alla ändringar går via CAB, och under högtrafik gäller ändringsstopp |

**Kända luckor:** Integrationerna mot externa parter är inte fullständigt dokumenterade i konfigurationsdatabasen. Ledtiden för säkerhetsprövning är cirka 15 dagar, vilket fördröjer onboardingen.

## SYS058 Passersystem

Passersystemet styr tillträdet till flygsidan och andra skyddade områden, och det är det högst klassade systemet i registret. Klassning enligt LIS: **K3-R3-T3**. Delar av systemet omfattas av säkerhetsskydd, och de delarna beskrivs i en separat skyddsanalys.

| Uppgift | Värde |
| --- | --- |
| Produkt | Genetec Synergis |
| Systemägare | Elin Åkesson (elin.akesson@swedin.flyg), enhetschef Flygplatssystem |
| Systemförvaltare | Yonas Haile (yonas.haile@swedin.flyg), Passer- och säkerhetssystem |
| Information | Passerkort, tillträdeszoner, passagehistorik, läsare och dörrmiljö |
| Behörighetsroller | Operatör, Behörighetshandläggare, Systemadministratör |
| Kontinuitet | Max 5 minuters avbrott (RTO); dörrcentraler fungerar lokalt vid nätavbrott |

**Motivering:** Felaktiga behörigheter kan ge obehöriga tillträde till flygsidan (R3). Passagehistoriken och zonindelningen är skyddsvärda (K3). Ett avbrott kan stoppa personal och leveranser (T3).

| Annex A-kontroll | Åtgärd |
| --- | --- |
| 7.2 Fysiskt tillträde | Kort och kod krävs till känsliga zoner, och kortet spärras direkt när anställningen upphör |
| 6.1 Bakgrundskontroll | All personal med tillgång till systemet är säkerhetsprövad |
| 8.20 Nätverkssäkerhet | Systemet ligger i ett eget nätsegment utan direkt internetåtkomst |
| 8.15 Loggning | Alla passager och behörighetsändringar loggas och sparas i 12 månader |
| 5.18 Åtkomsträttigheter | Tillträdesbehörigheter gås igenom varje kvartal |

**Kända luckor:** Passerkort beställs i en separat process utanför behörighetshanteringen (IGA). Det ger dubbelarbete, och nyanställda får inte en samlad bild av vad som återstår.

## Koppling till ISO/IEC 27001 Annex A

Tabellen visar vilka kontroller i Annex A som de dokumenterade systemen använder. Numreringen följer 2022 års utgåva, och kontrollernas namn är fritt översatta.

| Kontroll | Område | System |
| --- | --- | --- |
| 5.12 Klassning av information | Organisatorisk | Alla 59, enligt LIS |
| 5.15 Åtkomststyrning | Organisatorisk | IGA |
| 5.16 Identitetshantering | Organisatorisk | IGA |
| 5.18 Åtkomsträttigheter | Organisatorisk | IGA, Passersystem |
| 5.19 Leverantörsrelationer | Organisatorisk | AODB |
| 5.23 Molntjänster | Organisatorisk | ITSM |
| 5.24 Incidenthantering | Organisatorisk | ITSM |
| 5.30 IKT-beredskap för kontinuitet | Organisatorisk | ITSM, AODB |
| 5.34 Skydd av personuppgifter | Organisatorisk | ITSM |
| 6.1 Bakgrundskontroll | Personal | AODB, Passersystem |
| 7.2 Fysiskt tillträde | Fysisk | Passersystem |
| 8.1 Slutpunktsenheter | Teknisk | Intune |
| 8.2 Privilegierade åtkomsträttigheter | Teknisk | IGA, Intune |
| 8.9 Konfigurationshantering | Teknisk | Intune |
| 8.15 Loggning | Teknisk | IGA, Passersystem |
| 8.16 Övervakning | Teknisk | AODB |
| 8.20 Nätverkssäkerhet | Teknisk | Passersystem |
| 8.32 Ändringshantering | Teknisk | Intune, AODB |

De kända luckorna i systemavsnitten bör åtgärdas innan nya system införs. Tre av dem gäller onboarding: rollprofiler saknas, det tar lång tid att få säkerhetsprövning, och passerkort beställs i en separat process.

## Källor

- [MSBFS 2020:6, föreskrifter om informationssäkerhet för statliga myndigheter](https://lagen.nu/msbfs/2020:6)
- [Klassningsmatris baserad på MSB:s workshopmaterial, Högskolan Dalarna](https://www.du.se/globalassets/medarbetarwebb/stod-och-service/informationsforvaltning-juridik-och-dataskydd/klassningsmatris-hda.pdf)
- [Informationsklassning enligt MCF:s metodstöd, Stockholms universitet](https://medarbetare.su.se/en/support-and-service/safety-and-crisis-management/information-security/information-classification)
- [MCF, remissversion om säkerhetsåtgärder, hänvisning till SS-ISO/IEC 27001:2022 och 27002:2022](https://www.mcf.se/contentassets/2f9334a18345476ebbd422be1f9d1218/mcf-2026-04554-remissversion-sakerhetsatgarder-och-utbildning.pdf)
