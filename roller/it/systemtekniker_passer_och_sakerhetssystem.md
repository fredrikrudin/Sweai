# Rollbeskrivning – Systemtekniker – Passer- och säkerhetssystem

> Fiktiv rollbeskrivning för SweDin Airports. Allt är påhittat och används som testdata.

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Systemtekniker |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Flygplatssystem |
| Grupp | Passer- och säkerhetssystem |
| Rapporterar till | Teamledare (Timo Virtanen) |
| Antal i testdatan | 2 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4270 (2) |

## Syfte

syfte

## Huvuduppgifter

- u
- p
- p
- g

## Kompetens och krav

- k
- o
- m
- p
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-PASS | Rollpaket Passer- och säkerhetssystem | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 20 |
| PKG-T-ADMIN | Tillägg adminkonto | Tilläggspaket | Chef, systemägare och säkerhetschef | Nej | 5 |
| PKG-T-FLYGSIDA | Tillägg flygsidan | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 20 |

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
| SYS058 | Passersystem | Systemadministratör | Rollbehörighet | OT | 20 | Ja |
| SYS059 | Videoövervakning | Systemadministratör | Rollbehörighet | OT | 20 | Ja |
| SYS010 | Privilegierade konton (PAM) | Användare av adminkonto | Rollbehörighet | MGMT | 5 | Ja |
| SYS024 | Nätverksåtkomstkontroll | Helpdesk | Rollbehörighet | MGMT | 5 | Ja |
| FLY010 | Kortproduktion och ID-kort | Systemadministratör | Rollbehörighet | OT | 20 | Ja |
| FLY011 | Säkerhetskontroll, skannerhantering | Systemadministratör | Rollbehörighet | OT | 20 | Ja |
| FLY002 | Flygfältsbelysning (AGL) | Systemadministratör | Rollbehörighet | OT | 20 | Ja |
| FLY009 | Körtillstånd flygsidan | Administratör | Rollbehörighet | SERVER | 2 | Nej |
| FLY021 | Räddningstjänstens larmsystem (ARFF) | Systemadministratör | Rollbehörighet | OT | 15 | Ja |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (2)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (2)) |
| Mobiltyp i testdatan | iOS (1), Android (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT010 Leverantörsportal flygfältsbelysning, EXT015 Kartplattform för flygplatsen, EXT013 Utbildningsportal flygplatssäkerhet |
| SaaS-tjänster | – |
| Ärenden och beställningar | ServiceNow (it.swedin.flyg) och Omada (omada.swedin.flyg) |

## Åtkomst

### Konton

| Konto | Behov |
| --- | --- |
| Användarkonto | `fornamn.efternamn@swedin.flyg` i Entra ID |
| Adminkonto | Ja för den som har administratörsroll (1 av 2 i testdatan har ett), med Entra ID P1 |
| Villkorlig åtkomst | MFA alltid, kompatibel enhet krävs för Microsoft 365, FIDO2 krävs för adminkonton |

### Nätverk och NAC

| Enhet | Nivå i PortWarden NAC | Regel | Krav |
| --- | --- | --- | --- |
| Dator | 4 – Användare och enhet | NAC-02 (CLIENT-OP) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |
| Adminkonto via hoppserver | 5 – Privilegierad | NAC-01 (MGMT) | Allt på nivå 4 plus SG-Adm-konton och FIDO2 |

Zoner som rollen behöver nå: MGMT, MOLN, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (2). VPN-profil: – (2). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde
- Tekniska utrymmen
- Säkerhetsklassade utrymmen

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 2 (1), Säkerhetsklass 3 (1); registerkontroll: Uppföljning pågår (1), Genomförd (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P111 | Yonas Haile | yonas.haile@swedin.flyg |
| P113 | Tiina Salminen | tiina.salminen@swedin.flyg |

