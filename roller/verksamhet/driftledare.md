# Rollbeskrivning – Driftledare – Ledningscentral (APOC)

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Driftledare |
| Organisation | Verksamheten |
| Enhet eller avdelning | Ledningscentral (APOC) |
| Grupp | Ledningscentral (APOC) |
| Rapporterar till | Chef ledningscentral (Håkan Gustafsson) |
| Antal i testdatan | 3 |
| Placering | Edsbyn (3) |
| Kostnadsställe | KS-5160 (3) |

## Syfte

Leder den löpande driften i APOC under sitt skift.

## Huvuduppgifter

- Följer trafiken i AODB och A-CDM
- Fördelar gate och uppställningsplatser
- Leder åtgärder vid störningar
- Larmar räddningstjänst och IT vid behov

## Kompetens och krav

- Erfarenhet av flygplatsdrift
- Kunskap om AODB och A-CDM
- Beslutsförmåga
- Skiftvana
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

Verksamheten har ännu inga behörighetspaket i Omada. Varje system beställs för sig, se *Kända luckor* i README.

### System och behörighetsroller

| ID | System | Behörighetsroll | Typ | Zon | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- | --- | --- |
| SYS001 | E-post och kalender | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS002 | Teams | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS003 | Intranät | Läsare | Grundbehörighet | MOLN | 0 | Nej |
| SYS007 | Katalogtjänst och identitet | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS015 | Ärendehantering ITSM | Självservice | Grundbehörighet | MOLN | 0 | Nej |
| SYS044 | HR-system | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS009 | Behörighetshantering (IGA) | Beställare | Grundbehörighet | SERVER | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Rapportör | Grundbehörighet | SERVER | 0 | Nej |
| FLY020 | Flygplatsens ledningscentral (APOC) | Driftledare | Rollbehörighet | OP | 15 | Ja |
| SYS050 | Flygplatsdatabas (AODB) | Operativ användare | Rollbehörighet | OP | 15 | Ja |
| SYS052 | Resursplanering gate och uppställningsplats | Planerare | Rollbehörighet | OP | 5 | Nej |
| SYS053 | Samordnad beslutsdata (A-CDM) | Operativ användare | Rollbehörighet | OP | 15 | Ja |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Larmoperatör | Rollbehörighet | OT | 15 | Ja |
| FLY020 | Flygplatsens ledningscentral (APOC) | Administratör | Verksamhetsadministratör | OP | 15 | Ja |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

David Gustafsson är verksamhetsadministratör i FLY020 Flygplatsens ledningscentral (APOC). Rollen ska användas med ett separat adminkonto, men i testdatan har personen inget (Sys-adm-konto = Nej). Det kan användas som testfall för behörighetsgranskning.

**Längsta ledtid:** 15 arbetsdagar. Chefen beställer senast 17 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (3)) |
| Utrustning | Delad dator på arbetsplatsen och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (2), Authenticator + nyckel (passkey) (1)) |
| Mobiltyp i testdatan | iOS (3) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | – |
| SaaS-tjänster | – |
| Ärenden och beställningar | ServiceNow (it.swedin.flyg) och Omada (omada.swedin.flyg) |

## Åtkomst

### Konton

| Konto | Behov |
| --- | --- |
| Användarkonto | `fornamn.efternamn@swedin.flyg` i Entra ID |
| Adminkonto | Nej |
| Villkorlig åtkomst | MFA alltid, kompatibel enhet krävs för Microsoft 365 |

### Nätverk och NAC

| Enhet | Nivå i PortWarden NAC | Regel | Krav |
| --- | --- | --- | --- |
| Dator | 4 – Användare och enhet | NAC-02 (CLIENT-OP) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |

Zoner som rollen behöver nå: MOLN, OP, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (3). VPN-profil: – (3). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Terminal landsida
- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (3); registerkontroll: Genomförd (3). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V008 | David Gustafsson | david.gustafsson@swedin.flyg |
| V009 | Satu Hämäläinen | satu.hamalainen@swedin.flyg |
| V011 | Björn Hägglund | bjorn.hagglund@swedin.flyg |

