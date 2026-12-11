# Rollbeskrivning – Servicedesktekniker – Servicedesk (1st line)

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Servicedesktekniker |
| Organisation | IT-avdelningen |
| Enhet eller avdelning | Användarservice |
| Grupp | Servicedesk (1st line) |
| Rapporterar till | Gruppchef (Maria Lundgren) |
| Antal i testdatan | 14 |
| Placering | Huvudkontoret i Edsbyn, med arbete på alla tre flygplatserna |
| Kostnadsställe | KS-4300 (14) |

## Syfte

Första linjens support. Tar emot ärenden i telefon, chatt och portal och löser så många som möjligt direkt.

## Huvuduppgifter

- Tar emot och registrerar ärenden i ServiceNow
- Löser vanliga problem: lösenord, MFA, Teams, skrivare och appar
- Eskalerar till rätt grupp med bra beskrivning
- Hjälper nyanställda med MFA och första inloggningen
- Följer upp och stänger ärenden

## Kompetens och krav

- Erfarenhet av kundsupport inom IT
- Grundkunskap om Windows, Microsoft 365 och mobiler
- God svenska och engelska i tal och skrift
- Lugn och serviceinriktad

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-GRUND-IT | Grundpaket IT | Grundpaket | Ingen (automatiskt) | Nej | 1 |
| PKG-R-SD | Rollpaket Servicedesk (1st line) | Rollpaket | Chef och systemägare | Nej | 5 |
| PKG-T-JOUR | Tillägg jour och beredskap | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 15 |
| PKG-T-VPN | Tillägg distansarbete (VPN) | Tilläggspaket | Chef | Nej | 1 |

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
| SYS014 | Fjärrsupport | Supporttekniker | Rollbehörighet | DMZ | 2 | Nej |
| SYS011 | Klienthantering | Helpdeskoperatör | Rollbehörighet | MOLN | 3 | Nej |
| SYS007 | Katalogtjänst och identitet | Helpdeskadministratör | Rollbehörighet | MOLN | 0 | Nej |
| SYS008 | Active Directory | Kontooperatör | Rollbehörighet | SERVER | 0 | Nej |
| SYS016 | Konfigurationsdatabas | Läsbehörighet | Rollbehörighet | MOLN | 2 | Nej |
| FLY013 | Boardingkortsläsare vid gate (BGR) | Supporttekniker | Rollbehörighet | OP | 5 | Nej |
| FLY014 | Högtalarsystem och utrop (PA) | Utropare | Rollbehörighet | OP | 3 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Säkerhetsprövning krävs bara för den som får PKG-T-JOUR (tillägg jour och beredskap).

**Längsta ledtid:** 15 arbetsdagar. Chefen beställer senast 17 arbetsdagar före startdatum (ledtid plus två dagar för attest).

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (14)) |
| Utrustning | Bärbar dator (Windows) och tjänstemobil |
| MFA | Authenticator (nummermatchning) (i testdatan: Authenticator (nummermatchning) (14)) |
| Mobiltyp i testdatan | iOS (13), Android (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT013 Utbildningsportal flygplatssäkerhet |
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

Zoner som rollen behöver nå: DMZ, MOLN, OP, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (7), Hemma 2 dagar/vecka (6), Hemma 3–4 dagar/vecka (1). VPN-profil: – (7), Kontor (7). Rollen kan arbeta hemifrån enligt överenskommelse med chefen; profilen Admin krävs för adminkonto. Se [VPN](../../vpn/VPN_instruktion.md).

### Fysisk åtkomst (passerkort)

- Kontor

### Säkerhetsskydd

Rollen kräver normalt inte placering i säkerhetsklass. I testdatan: Ingen (13), Säkerhetsklass 3 (1); registerkontroll: Ej aktuell (13), Genomförd (1). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P022 | Camilla Björk | camilla.bjork@swedin.flyg |
| P023 | Mikael Dahl | mikael.dahl@swedin.flyg |
| P024 | Helena Westerlund | helena.westerlund@swedin.flyg |
| P025 | Linh Tran | linh.tran@swedin.flyg |
| P026 | Ulrika Norberg | ulrika.norberg@swedin.flyg |
| P027 | Matilda Wallin | matilda.wallin@swedin.flyg |
| P028 | Sofia Falk | sofia.falk@swedin.flyg |
| P029 | Samuel Gebremedhin | samuel.gebremedhin@swedin.flyg |
| P030 | Sara Björk | sara.bjork@swedin.flyg |
| P031 | Johanna Strand | johanna.strand@swedin.flyg |
| P032 | Anna Norberg | anna.norberg@swedin.flyg |
| P033 | Anna Holm | anna.holm@swedin.flyg |
| P034 | Nazanin Farahani | nazanin.farahani@swedin.flyg |
| P035 | Omar Rahman | omar.rahman@swedin.flyg |

