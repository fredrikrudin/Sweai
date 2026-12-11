# Arkitekturskisser – SweDin Airports

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../README.md#om-datan--allt-är-fiktivt).

Sex fiktiva arkitekturskisser över SweDins system, integrationer och beroenden. Skisserna bygger på datan i repot: [systemregistret](../systemregister/README.md), [flygsystemen](../flygsystem/Flygsystem.md), [nätverkszonerna](../sakerhet/README.md) och [integrationerna](../integrationer/README.md).

## Filer

| Fil | Innehåll |
| --- | --- |
| `SweDin_Airports_arkitekturskisser.pdf` | Alla sex skisser i en PDF, en skiss per sida |
| `SweDin_Airports_arkitekturskisser.vsdx` | Alla sex skisser i en Visio-fil, en skiss per sida. Former, ramar och pilar kan flyttas och redigeras i Visio. |
| `0x_*.pdf` och `0x_*.svg` | Varje skiss för sig som PDF och SVG |
| `0x_*.dot` | Källfiler i Graphviz-format, för den som vill ändra och skapa skisserna igen |

## Skisserna

| Nr | Skiss | Visar |
| --- | --- | --- |
| 1 | Systemlandskap per nätverkszon | De viktigaste systemen i varje zon (INTERNET, DMZ, MOLN, CLIENT, SERVER, OP, IOT, OT och MGMT) och flödena mellan dem. Röd ram markerar system som många andra är beroende av. |
| 2 | Integrationer mot affärssystem och HR-system | De tio externa API:erna, API-gatewayen och WAF i DMZ, MuleSoft, SAP, Workday, Key Vault, landningszonen och loggning. |
| 3 | Identitet, behörighet och åtkomst | Flödet från HR-systemet till konto i Entra ID, behörighetspaket i Omada, adminkonto i CyberArk, certifikat, NAC och passerkort. |
| 4 | Flygplatsdrift | AODB som nav för skyltning, incheckning, bagageavstämning, A-CDM, APOC, bryggor och debitering, med kopplingarna till flygbolag och OT. |
| 5 | Beroenden och kritikalitet | Vilka verksamhetssystem och plattformar som är beroende av den gemensamma basen (nät, AD, Entra ID, PKI, virtualisering). Underlag för kontinuitetsplanering och NIS2-riskanalys. |
| 6 | Nätverkszoner och tillåtna flöden | En förenklad bild av flödesmatrisen. Alla flöden som inte visas är nekade. |

## Teckenförklaring

- **Färg på ramen** visar nätverkszonen, med samma färger i alla skisser.
- **Röd tjock kant** betyder ett kritiskt beroende.
- **Streckad linje** betyder ett indirekt eller manuellt flöde, eller ett certifikat som hämtas.
- **Lila linje** betyder administrativ åtkomst via CyberArk.
- **Blå linje** betyder trafik till eller från externa tjänster.
