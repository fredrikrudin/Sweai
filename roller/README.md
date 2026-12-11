# Rollbeskrivningar – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Fiktiva rollbeskrivningar för alla roller i testdatan: 40 roller på IT-avdelningen (80 medarbetare) och 81 i verksamheten, en Markdown-fil per roll. Varje beskrivning innehåller:

- **Om rollen:** grupp, chef, antal, placering och kostnadsställe
- **Syfte, huvuduppgifter och kompetens**
- **Behov av behörighet:** behörighetspaket i Omada och varje system med behörighetsroll, zon, ledtid och om säkerhetsprövning krävs
- **IT-verktyg:** licens, utrustning, MFA, Microsoft 365, externa appar och SaaS-tjänster
- **Åtkomst:** konton, nivå i PortWarden NAC, zoner, distansarbete, fysisk åtkomst och säkerhetsskydd
- **Personer med rollen** i testdatan

Beskrivningarna genereras från datan i repot (organisation, verksamhet, systemregister, flygsystem, behörighetspaket och säkerhet). Värden markerade *i testdatan* visar hur det faktiskt ser ut, så avvikelser mellan krav och verklighet kan användas i tester, till exempel en person som saknar säkerhetsklass i en roll som kräver det.

`Rollkatalog.csv` sammanfattar alla roller i en tabell.

Grupp- och enhetschefer har en fil per grupp eller enhet, eftersom behörigheterna skiljer sig. Rollen Servicedesktekniker finns också som utförlig befattningsbeskrivning i `04_Befattningsbeskrivning_Servicedesktekniker.docx`.

## IT-avdelningen

| Roll | Grupp/avdelning | Antal | Licens | Säkerhetsprövning | Ledtid |
| --- | --- | --- | --- | --- | --- |
| [IT-chef (CIO)](it/it_chef_cio.md) | Ledning | 1 | E5 | Ja | 20 |
| [Säkerhetschef IT](it/sakerhetschef_it.md) | IT-säkerhet | 1 | E5 | Ja | 20 |
| [Informationssäkerhetsspecialist](it/informationssakerhetsspecialist.md) | IT-säkerhet | 2 | E5 | Ja | 20 |
| [Säkerhetsskyddsspecialist](it/sakerhetsskyddsspecialist.md) | IT-säkerhet | 1 | E5 | Ja | 20 |
| [Säkerhetsanalytiker (SOC)](it/sakerhetsanalytiker_soc.md) | IT-säkerhet | 2 | E5 | Ja | 20 |
| [Chefsarkitekt](it/chefsarkitekt.md) | Arkitektur | 1 | E5 | Nej | 3 |
| [Enterprisearkitekt](it/enterprisearkitekt.md) | Arkitektur | 1 | E5 | Nej | 3 |
| [Lösningsarkitekt](it/losningsarkitekt.md) | Arkitektur | 3 | E5 | Nej | 3 |
| [Enhetschef](it/enhetschef_anvandarservice.md) | Användarservice | 1 | E5 | Ja | 20 |
| [Gruppchef](it/gruppchef_servicedesk_1st_line.md) | Servicedesk (1st line) | 1 | E5 | Nej | 15 |
| [Servicedesktekniker](it/servicedesktekniker.md) | Servicedesk (1st line) | 14 | E5 | Nej | 15 |
| [Gruppchef](it/gruppchef_klient_och_arbetsplats.md) | Klient och arbetsplats | 1 | E5 | Ja | 5 |
| [Klienttekniker](it/klienttekniker.md) | Klient och arbetsplats | 4 | E5 | Ja | 5 |
| [Intune-specialist](it/intune_specialist.md) | Klient och arbetsplats | 3 | E5 | Ja | 5 |
| [Teamledare](it/teamledare_mobila_enheter.md) | Mobila enheter | 1 | E5 | Nej | 3 |
| [Mobilitetsspecialist](it/mobilitetsspecialist.md) | Mobila enheter | 3 | E5 | Nej | 3 |
| [Enhetschef](it/enhetschef_infrastruktur_och_drift.md) | Infrastruktur och drift | 1 | E5 | Ja | 20 |
| [Gruppchef](it/gruppchef_natverk_och_kommunikation.md) | Nätverk och kommunikation | 1 | E5 | Ja | 20 |
| [Nätverkstekniker](it/natverkstekniker.md) | Nätverk och kommunikation | 4 | E5 | Ja | 20 |
| [Nätverksspecialist](it/natverksspecialist.md) | Nätverk och kommunikation | 3 | E5 | Ja | 20 |
| [Gruppchef](it/gruppchef_server_lagring_och_moln.md) | Server, lagring och moln | 1 | E5 | Ja | 15 |
| [Drifttekniker server](it/drifttekniker_server.md) | Server, lagring och moln | 4 | E5 | Ja | 15 |
| [Molnspecialist](it/molnspecialist.md) | Server, lagring och moln | 4 | E5 | Ja | 15 |
| [Teamledare](it/teamledare_identitet_och_behorighet.md) | Identitet och behörighet | 1 | E5 | Ja | 5 |
| [IAM-specialist](it/iam_specialist.md) | Identitet och behörighet | 4 | E5 | Ja | 5 |
| [Enhetschef](it/enhetschef_it_servicestyrning.md) | IT-servicestyrning | 1 | E5 | Ja | 20 |
| [Teamledare](it/teamledare_incident_och_problem.md) | Incident och problem | 1 | E5 | Nej | 2 |
| [Incidentansvarig](it/incidentansvarig.md) | Incident och problem | 2 | E5 | Nej | 2 |
| [Problemansvarig](it/problemansvarig.md) | Incident och problem | 1 | E5 | Nej | 2 |
| [Teamledare](it/teamledare_andring_och_cab.md) | Ändring och CAB | 1 | E5 | Nej | 2 |
| [Change manager](it/change_manager.md) | Ändring och CAB | 1 | E5 | Nej | 2 |
| [Teamledare](it/teamledare_release.md) | Release | 1 | E5 | Nej | 2 |
| [Releaseansvarig](it/releaseansvarig.md) | Release | 1 | E5 | Nej | 2 |
| [Teamledare](it/teamledare_cmdb_och_konfiguration.md) | CMDB och konfiguration | 1 | E5 | Nej | 2 |
| [Konfigurationsansvarig](it/konfigurationsansvarig.md) | CMDB och konfiguration | 1 | E5 | Nej | 2 |
| [Teamledare](it/teamledare_cybersakerhet.md) | Cybersäkerhet | 1 | E5 | Ja | 20 |
| [Cybersäkerhetsspecialist](it/cybersakerhetsspecialist.md) | Cybersäkerhet | 1 | E5 | Ja | 20 |
| [OT-säkerhetsspecialist](it/ot_sakerhetsspecialist.md) | Cybersäkerhet | 1 | E5 | Ja | 20 |
| [Dataskyddsombud (DPO)](it/dataskyddsombud_dpo.md) | Dataskydd | 1 | E5 | Nej | 20 |
| [Biträdande dataskyddsombud](it/bitradande_dataskyddsombud.md) | Dataskydd | 2 | E5 | Nej | 20 |

## Verksamheten

| Roll | Grupp/avdelning | Antal | Licens | Säkerhetsprövning | Ledtid |
| --- | --- | --- | --- | --- | --- |
| [Driftdirektör](verksamhet/driftdirektor.md) | Flygplatsledning | 1 | E5 | Ja | 15 |
| [Flygplatschef Edsbyn](verksamhet/flygplatschef_edsbyn.md) | Flygplatsledning | 1 | E5 | Ja | 15 |
| [Flygplatschef Öregrund](verksamhet/flygplatschef_oregrund.md) | Flygplatsledning | 1 | E5 | Ja | 15 |
| [Flygplatschef Bohus](verksamhet/flygplatschef_bohus.md) | Flygplatsledning | 1 | E5 | Ja | 15 |
| [Chef ledningscentral](verksamhet/chef_ledningscentral.md) | Ledningscentral (APOC) | 1 | E5 | Ja | 15 |
| [Trafikledare flygsida](verksamhet/trafikledare_flygsida.md) | Ledningscentral (APOC) | 4 | E5 | Ja | 20 |
| [Driftledare](verksamhet/driftledare.md) | Ledningscentral (APOC) | 3 | E5 | Ja | 15 |
| [Chef säkerhetskontroll](verksamhet/chef_sakerhetskontroll.md) | Säkerhetskontroll | 1 | E5 | Ja | 20 |
| [Säkerhetskontrollant](verksamhet/sakerhetskontrollant.md) | Säkerhetskontroll | 9 | F3 | Ja | 20 |
| [Gruppledare säkerhetskontroll](verksamhet/gruppledare_sakerhetskontroll.md) | Säkerhetskontroll | 8 | F3 | Ja | 20 |
| [Räddningschef](verksamhet/raddningschef.md) | Räddningstjänst | 1 | E5 | Ja | 20 |
| [Brandman](verksamhet/brandman.md) | Räddningstjänst | 4 | F3 | Ja | 20 |
| [Styrkeledare](verksamhet/styrkeledare.md) | Räddningstjänst | 6 | F3 | Ja | 20 |
| [Chef terminal och kundservice](verksamhet/chef_terminal_och_kundservice.md) | Terminal och kundservice | 1 | E5 | Ja | 5 |
| [Kundvärd](verksamhet/kundvard.md) | Terminal och kundservice | 6 | F3 | Ja | 3 |
| [Informationsvärd](verksamhet/informationsvard.md) | Terminal och kundservice | 4 | F3 | Ja | 5 |
| [Assistans för resenärer](verksamhet/assistans_for_resenarer.md) | Terminal och kundservice | 2 | F3 | Ja | 15 |
| [Chef markservice](verksamhet/chef_markservice.md) | Markservice och ramp | 1 | E5 | Ja | 3 |
| [Avisningsledare](verksamhet/avisningsledare.md) | Markservice och ramp | 4 | F3 | Ja | 20 |
| [Fordonsförare flygsida](verksamhet/fordonsforare_flygsida.md) | Markservice och ramp | 4 | F3 | Ja | 3 |
| [Avisningsoperatör](verksamhet/avisningsoperator.md) | Markservice och ramp | 3 | F3 | Ja | 3 |
| [Rampagent](verksamhet/rampagent.md) | Markservice och ramp | 1 | F3 | Ja | 3 |
| [Chef teknik och fastighet](verksamhet/chef_teknik_och_fastighet.md) | Teknik och fastighet | 1 | E5 | Ja | 20 |
| [Fastighetstekniker](verksamhet/fastighetstekniker.md) | Teknik och fastighet | 3 | F3 | Ja | 7 |
| [Elektriker](verksamhet/elektriker.md) | Teknik och fastighet | 4 | F3 | Ja | 20 |
| [Underhållstekniker banbelysning](verksamhet/underhallstekniker_banbelysning.md) | Teknik och fastighet | 1 | F3 | Ja | 20 |
| [Ekonomichef](verksamhet/ekonomichef.md) | Ekonomi | 1 | E5 | Nej | 5 |
| [Redovisningsekonom](verksamhet/redovisningsekonom.md) | Ekonomi | 1 | F3 | Nej | 5 |
| [Controller](verksamhet/controller.md) | Ekonomi | 2 | F3 | Nej | 5 |
| [Debiteringshandläggare](verksamhet/debiteringshandlaggare.md) | Ekonomi | 1 | E5 | Ja | 15 |
| [HR-chef](verksamhet/hr_chef.md) | HR | 1 | E5 | Nej | 1 |
| [HR-partner](verksamhet/hr_partner.md) | HR | 1 | F3 | Nej | 0 |
| [Lönespecialist](verksamhet/lonespecialist.md) | HR | 1 | F3 | Nej | 5 |
| [Personalplanerare](verksamhet/personalplanerare.md) | HR | 1 | E5 | Nej | 0 |
| [Kommunikationschef](verksamhet/kommunikationschef.md) | Kommunikation | 1 | E5 | Ja | 15 |
| [Kommunikatör](verksamhet/kommunikator.md) | Kommunikation | 2 | F3 | Nej | 5 |
| [Kommersiell chef](verksamhet/kommersiell_chef.md) | Kommersiell verksamhet | 1 | E5 | Nej | 2 |
| [Affärsutvecklare](verksamhet/affarsutvecklare.md) | Kommersiell verksamhet | 1 | F3 | Nej | 1 |
| [Parkeringsansvarig](verksamhet/parkeringsansvarig.md) | Kommersiell verksamhet | 1 | E5 | Nej | 2 |
| [Hyresgästansvarig](verksamhet/hyresgastansvarig.md) | Kommersiell verksamhet | 1 | F3 | Ja | 2 |
| [Flygsäkerhetschef](verksamhet/flygsakerhetschef.md) | Flygsäkerhet och miljö | 1 | E5 | Ja | 5 |
| [Viltansvarig](verksamhet/viltansvarig.md) | Flygsäkerhet och miljö | 1 | E5 | Ja | 20 |
| [Flygsäkerhetshandläggare](verksamhet/flygsakerhetshandlaggare.md) | Flygsäkerhet och miljö | 1 | F3 | Ja | 1 |
| [Miljöhandläggare](verksamhet/miljohandlaggare.md) | Flygsäkerhet och miljö | 1 | E5 | Ja | 2 |
| [Säkerhetschef](verksamhet/sakerhetschef.md) | Säkerhetsenhet | 1 | E5 | Ja | 20 |
| [Passerkortshandläggare](verksamhet/passerkortshandlaggare.md) | Säkerhetsenhet | 2 | E5 | Ja | 20 |
| [Säkerhetshandläggare](verksamhet/sakerhetshandlaggare.md) | Säkerhetsenhet | 1 | E5 | Ja | 20 |
| [Verksamhetsarkitekt](verksamhet/verksamhetsarkitekt.md) | Flygplatsledning | 1 | E5 | Nej | 0 |
| [Chef styrning och leverantörer](verksamhet/chef_styrning_och_leverantorer.md) | Styrning och leverantörer | 1 | E5 | Nej | 5 |
| [IT-controller](verksamhet/it_controller.md) | Styrning och leverantörer | 2 | E5 | Nej | 5 |
| [Avtals- och leverantörsansvarig](verksamhet/avtals_och_leverantorsansvarig.md) | Styrning och leverantörer | 2 | E5 | Nej | 5 |
| [Licensansvarig](verksamhet/licensansvarig.md) | Styrning och leverantörer | 1 | E5 | Nej | 5 |
| [Gruppchef](verksamhet/gruppchef_teknisk_support_i_terminal.md) | Teknisk support i terminal | 1 | E5 | Ja | 20 |
| [Fälttekniker](verksamhet/falttekniker.md) | Teknisk support i terminal | 6 | E5 | Ja | 20 |
| [Gruppchef](verksamhet/gruppchef_driftcentral_24_7.md) | Driftcentral 24/7 | 1 | E5 | Ja | 15 |
| [Driftoperatör](verksamhet/driftoperator.md) | Driftcentral 24/7 | 11 | E5 | Ja | 15 |
| [Chef flygplatssystem](verksamhet/chef_flygplatssystem.md) | Avdelningsledning | 1 | E5 | Ja | 15 |
| [Gruppchef](verksamhet/gruppchef_flyginformation_och_skyltning.md) | Flyginformation och skyltning | 1 | E5 | Ja | 15 |
| [Systemförvaltare](verksamhet/systemforvaltare_flyginformation_och_skyltning.md) | Flyginformation och skyltning | 3 | E5 | Ja | 15 |
| [Systemtekniker](verksamhet/systemtekniker_flyginformation_och_skyltning.md) | Flyginformation och skyltning | 2 | E5 | Ja | 15 |
| [Gruppchef](verksamhet/gruppchef_incheckning_och_gate.md) | Incheckning och gate | 1 | E5 | Ja | 20 |
| [Systemtekniker](verksamhet/systemtekniker_incheckning_och_gate.md) | Incheckning och gate | 3 | E5 | Ja | 20 |
| [Systemförvaltare](verksamhet/systemforvaltare_incheckning_och_gate.md) | Incheckning och gate | 2 | E5 | Ja | 20 |
| [Gruppchef](verksamhet/gruppchef_bagagesystem.md) | Bagagesystem | 1 | E5 | Ja | 20 |
| [Systemtekniker bagage](verksamhet/systemtekniker_bagage.md) | Bagagesystem | 3 | E5 | Ja | 20 |
| [Automationsingenjör](verksamhet/automationsingenjor.md) | Bagagesystem | 3 | E5 | Ja | 20 |
| [Teamledare](verksamhet/teamledare_passer_och_sakerhetssystem.md) | Passer- och säkerhetssystem | 1 | E5 | Ja | 20 |
| [Systemtekniker](verksamhet/systemtekniker_passer_och_sakerhetssystem.md) | Passer- och säkerhetssystem | 2 | E5 | Ja | 20 |
| [Systemförvaltare](verksamhet/systemforvaltare_passer_och_sakerhetssystem.md) | Passer- och säkerhetssystem | 2 | E5 | Ja | 20 |
| [Chef digitalisering och verksamhetssystem](verksamhet/chef_digitalisering_och_verksamhetssystem.md) | Avdelningsledning | 1 | E5 | Ja | 15 |
| [Teamledare](verksamhet/teamledare_ekonomi_och_hr_system.md) | Ekonomi- och HR-system | 1 | E5 | Nej | 5 |
| [Systemförvaltare](verksamhet/systemforvaltare_ekonomi_och_hr_system.md) | Ekonomi- och HR-system | 4 | E5 | Nej | 5 |
| [Teamledare](verksamhet/teamledare_integration.md) | Integration | 1 | E5 | Ja | 15 |
| [Integrationsutvecklare](verksamhet/integrationsutvecklare.md) | Integration | 4 | E5 | Ja | 15 |
| [Gruppchef](verksamhet/gruppchef_utveckling.md) | Utveckling | 1 | E5 | Nej | 3 |
| [Systemutvecklare](verksamhet/systemutvecklare.md) | Utveckling | 4 | E5 | Nej | 3 |
| [Testare](verksamhet/testare.md) | Utveckling | 3 | E5 | Nej | 3 |
| [Gruppchef](verksamhet/gruppchef_data_analys_och_ai.md) | Data, analys och AI | 1 | E5 | Ja | 15 |
| [Dataingenjör](verksamhet/dataingenjor.md) | Data, analys och AI | 2 | E5 | Ja | 15 |
| [Dataanalytiker](verksamhet/dataanalytiker.md) | Data, analys och AI | 2 | E5 | Ja | 15 |
| [AI-specialist](verksamhet/ai_specialist.md) | Data, analys och AI | 1 | E5 | Ja | 15 |
