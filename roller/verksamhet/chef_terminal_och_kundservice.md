# Rollbeskrivning – Chef terminal och kundservice – Terminal och kundservice

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Chef terminal och kundservice |
| Organisation | Verksamheten |
| Enhet eller avdelning | Terminal och kundservice |
| Grupp | Terminal och kundservice |
| Rapporterar till | Driftdirektör (Göran Svedin) |
| Antal i testdatan | 1 |
| Placering | Edsbyn (1) |
| Kostnadsställe | KS-5220 (1) |

## Syfte

Leder terminalens kundservice och information.

## Huvuduppgifter

- Ansvarar för resenärernas upplevelse
- Leder kundvärdar och informationsvärdar
- Ansvarar för innehåll i skyltar och utrop
- Följer upp kundnöjdhet

## Kompetens och krav

- Erfarenhet av service och ledarskap
- Kunskap om flygplatsens processer
- Språkkunskaper
- Kunskap om tillgänglighet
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
| SYS051 | Flyginformationsskyltning (FIDS) | Innehållsredaktör | Rollbehörighet | OP | 5 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Innehållsredaktör | Rollbehörighet | OP | 3 | Nej |
| FLY015 | Hittegods och försenat bagage | Handläggare | Rollbehörighet | SERVER | 2 | Nej |
| SYS044 | HR-system | Chef | Rollbehörighet | MOLN | 0 | Nej |
| SYS009 | Behörighetshantering (IGA) | Attestant | Chefsbehörighet | SERVER | 0 | Nej |
| SYS045 | Tidrapportering | Attestant | Chefsbehörighet | MOLN | 0 | Nej |

**Längsta ledtid:** 5 arbetsdagar. Chefen beställer senast 7 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (1)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (1)) |
| Mobiltyp i testdatan | iOS (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | – |
| SaaS-tjänster | TerminalChat (SAAS004), CrewSync (SAAS002) |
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

Zoner som rollen behöver nå: MOLN, OP, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Hemma 2 dagar/vecka (1). VPN-profil: Kontor (1). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsbegränsat område (luftsida)

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Ingen (1); registerkontroll: Ej aktuell (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| V042 | Birgitta Norlin | birgitta.norlin@swedin.flyg |

