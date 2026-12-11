# Rollbeskrivning – Viltansvarig – Flygsäkerhet och miljö

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Viltansvarig |
| Organisation | Verksamheten |
| Enhet eller avdelning | Flygsäkerhet och miljö |
| Grupp | Flygsäkerhet och miljö |
| Rapporterar till | Flygsäkerhetschef (Sofie Åberg) |
| Antal i testdatan | 1 |
| Placering | Edsbyn (1) |
| Kostnadsställe | KS-5120 (1) |

## Syfte

Minskar risken för kollisioner med fåglar och vilt.

## Huvuduppgifter

- Inventerar fåglar och vilt
- Skrämmer bort djur
- Rapporterar observationer
- Samverkar med jägare och myndigheter

## Kompetens och krav

- Utbildning i viltkontroll
- Jaktlicens
- Radiocertifikat
- Körtillstånd för manöverområdet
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
| FLY025 | Fågel- och viltrapportering | Administratör | Rollbehörighet | SERVER | 1 | Nej |
| FLY022 | Radiokommunikation (Rakel-gränssnitt) | Användare | Rollbehörighet | OT | 20 | Ja |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Ulf Olsson är verksamhetsadministratör i FLY025 Fågel- och viltrapportering. Rollen ska användas med ett separat adminkonto, men i testdatan har personen inget (Sys-adm-konto = Nej). Det kan användas som testfall för behörighetsgranskning.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (1)) |
| Utrustning | Handdator (Zebra) eller robust surfplatta och tjänstemobil |
| MFA | Authenticator + nyckel (passkey) (i testdatan: Authenticator + nyckel (passkey) (1)) |
| Mobiltyp i testdatan | iOS (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | – |
| SaaS-tjänster | AeroForms (SAAS003) |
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
| Handdator eller surfplatta | 3 – Hanterad enhet | NAC-05 (MOBIL, även OP) | Enhetscertifikat från Intune |

Zoner som rollen behöver nå: MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (1). VPN-profil: – (1). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Ingen (1); registerkontroll: Ej aktuell (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V094 | Ulf Olsson | ulf.olsson@swedin.flyg |

