# Rollbeskrivning – Teamledare – Cybersäkerhet

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Teamledare |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Stab |
| Grupp | Cybersäkerhet |
| Rapporterar till | Säkerhetschef IT (Gustav Zielinski) |
| Antal i testdatan | 1 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4350 (1) |

## Syfte

Leder gruppen Cybersäkerhet, som ansvarar för penetrationstester, sårbarhetshantering, OT-säkerhet och tekniskt stöd vid cyberincidenter. Har personal-, budget- och arbetsmiljöansvar delegerat från enhetschefen och ser till att gruppen levererar enligt avtalade servicenivåer.

## Huvuduppgifter

- Planerar bemanning, kompetens och schema i gruppen
- Attesterar behörighetsbeställningar för gruppens medarbetare i Omada
- Följer upp ärenden, servicenivåer och risker och rapporterar till enhetschefen
- Leder introduktion av nyanställda och utser fadder
- Deltar i CAB och i större incidenter som rör gruppens system

## Kompetens och krav

- Erfarenhet av ledarskap i IT-verksamhet
- God kunskap om gruppens område: penetrationstester, sårbarhetshantering, OT-säkerhet och tekniskt stöd vid cyberincidenter
- ITIL Foundation
- Grundkunskap om LIS, säkerhetsskyddslagen och NIS2
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-CYB | Rollpaket Cybersäkerhet | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 20 |
| PKG-T-ADMIN | Tillägg adminkonto | Tilläggspaket | Chef, systemägare och säkerhetschef | Nej | 5 |
| PKG-T-FLYGSIDA | Tillägg flygsidan | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 20 |
| PKG-T-KRIS | Tillägg krisledning | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 20 |
| PKG-T-CHEF | Tillägg chef | Tilläggspaket | Chef | Nej | 2 |
| PKG-T-VPN-ADMIN | Tillägg distansarbete för administratörer (VPN) | Tilläggspaket | Chef, systemägare och säkerhetschef | Nej | 5 |

Flygplatspaket (PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH) beställs efter placering. Se [behörighetspaket](../../behorighetspaket/README.md).

### System och behörighetsroller

| ID | System | Behörighetsroll | Typ | Zon | Ledtid (dagar) | Säkerhetsprövning |
| --- | --- | --- | --- | --- | --- | --- |
| SYS001 | E-post och kalender | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS002 | Teams | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS003 | Intranät | Läsare | Grundbehörighet | MOLN | 0 | Nej |
| SYS004 | Fillagring | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS007 | Katalogtjänst och identitet | Användare | Grundbehörighet | MOLN | 0 | Nej |
| SYS044 | HR-system | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Medarbetare | Grundbehörighet | MOLN | 0 | Nej |
| SYS015 | Ärendehantering ITSM | Agent (ITIL) | Grundbehörighet | MOLN | 0 | Nej |
| SYS005 | Dokumentation och wiki | Läsare | Grundbehörighet | SERVER | 1 | Nej |
| SYS009 | Behörighetshantering (IGA) | Beställare | Grundbehörighet | SERVER | 0 | Nej |
| FLY024 | Avvikelserapportering (SMS) | Rapportör | Grundbehörighet | SERVER | 0 | Nej |
| FLY028 | Personalplanering markservice | Medarbetare | Grundbehörighet | SERVER | 0 | Nej |
| SYS032 | Säkerhetsövervakning (SIEM) | Responder | Rollbehörighet | MOLN | 7 | Ja |
| SYS033 | Sårbarhetsskanning | Administratör | Rollbehörighet | MGMT | 5 | Ja |
| SYS031 | Skydd för klienter och servrar | Säkerhetsoperatör | Rollbehörighet | MOLN | 3 | Nej |
| SYS021 | Loggplattform | Power user | Rollbehörighet | SERVER | 3 | Nej |
| SYS025 | Brandväggshantering | Läsbehörighet | Rollbehörighet | MGMT | 7 | Ja |
| SYS024 | Nätverksåtkomstkontroll | Helpdesk | Rollbehörighet | MGMT | 5 | Ja |
| SYS022 | Nätverksövervakning | Läsbehörighet | Rollbehörighet | MGMT | 3 | Nej |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | Rollbehörighet | MGMT | 5 | Ja |
| FLY011 | Säkerhetskontroll, skannerhantering | Övervakning | Rollbehörighet | OT | 20 | Ja |
| FLY023 | Krisledning och beredskap | Läsbehörighet | Rollbehörighet | SERVER | 15 | Ja |
| SYS009 | Behörighetshantering (IGA) | Attestant | Chefsbehörighet | SERVER | 0 | Nej |
| SYS044 | HR-system | Chef | Chefsbehörighet | MOLN | 0 | Nej |
| SYS045 | Tidrapportering | Attestant | Chefsbehörighet | MOLN | 0 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (1)) |
| Utrustning | Bärbar dator med prestanda för tester (Lenovo ThinkPad P16s), isolerad testdator, tjänstemobil och FIDO2-nyckel |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (1)) |
| Mobiltyp i testdatan | iOS (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT009 Hotinformation och CERT-portal, EXT013 Utbildningsportal flygplatssäkerhet |
| SaaS-tjänster | – |
| Ärenden och beställningar | ServiceNow (it.swedin.flyg) och Omada (omada.swedin.flyg) |

## Åtkomst

### Konton

| Konto | Behov |
| --- | --- |
| Användarkonto | `fornamn.efternamn@swedin.flyg` i Entra ID |
| Adminkonto | Ja för den som har administratörsroll (1 av 1 i testdatan har ett), med Entra ID P1 |
| Villkorlig åtkomst | MFA alltid, kompatibel enhet krävs för Microsoft 365, FIDO2 krävs för adminkonton |

### Nätverk och NAC

| Enhet | Nivå i PortWarden NAC | Regel | Krav |
| --- | --- | --- | --- |
| Dator | 4 – Användare och enhet | NAC-02 (CLIENT-OP) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |
| Adminkonto via hoppserver | 5 – Privilegierad | NAC-01 (MGMT) | Allt på nivå 4 plus SG-Adm-konton och FIDO2 |

Zoner som rollen behöver nå: MGMT, MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Hemma 2 dagar/vecka (1). VPN-profil: Admin (1). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde
- Tekniska utrymmen
- Säkerhetsklassade utrymmen

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (1); registerkontroll: Genomförd (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P151 | Amira Haddad | amira.haddad@swedin.flyg |

