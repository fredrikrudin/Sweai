# Rollbeskrivning – Passerkortshandläggare – Säkerhetsenhet

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Passerkortshandläggare |
| Organisation | Verksamheten |
| Enhet eller avdelning | Säkerhetsenhet |
| Grupp | Säkerhetsenhet |
| Rapporterar till | Säkerhetschef (Mikael Sandström) |
| Antal i testdatan | 2 |
| Placering | Edsbyn (2) |
| Kostnadsställe | KS-5190 (2) |

## Syfte

Handlägger passerkort och behörighet till säkerhetsbegränsade områden.

## Huvuduppgifter

- Tar emot ansökningar om passerkort
- Kontrollerar bakgrundskontroll och utbildning
- Lägger in behörighet i passersystemet
- Spärrar kort vid avslut

## Kompetens och krav

- Noggrannhet
- Kunskap om luftfartsskydd
- Sekretessmedvetenhet
- Systemvana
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
| SYS058 | Passersystem | Behörighetshandläggare | Rollbehörighet | OT | 20 | Ja |
| FLY010 | Kortproduktion och ID-kort | Kortproducent | Rollbehörighet | OT | 20 | Ja |
| FLY009 | Körtillstånd flygsidan | Handläggare | Rollbehörighet | SERVER | 2 | Nej |
| FLY009 | Körtillstånd flygsidan | Administratör | Verksamhetsadministratör | SERVER | 2 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Leif Dahlgren är verksamhetsadministratör i FLY009 Körtillstånd flygsidan. Rollen ska användas med ett separat adminkonto, men i testdatan har personen inget (Sys-adm-konto = Nej). Det kan användas som testfall för behörighetsgranskning.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (2)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator + nyckel (passkey) (i testdatan: Authenticator + nyckel (passkey) (1), Authenticator (nummermatchning) (1)) |
| Mobiltyp i testdatan | iOS (2) |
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

Zoner som rollen behöver nå: MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Hemma 2 dagar/vecka (2). VPN-profil: Kontor (2). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsklassade utrymmen

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (2); registerkontroll: Genomförd (2). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V098 | Leif Dahlgren | leif.dahlgren@swedin.flyg |
| V099 | Stefan Pettersson | stefan.pettersson@swedin.flyg |

