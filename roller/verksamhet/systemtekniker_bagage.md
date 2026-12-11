# Rollbeskrivning – Systemtekniker bagage – Bagagesystem

> **Fiktiv testdata.** Allt i det här dokumentet är påhittat: företaget SweDin Airports, personer, kontaktuppgifter, organisation, system, leverantörer, adresser, nätverk och säkerhetsuppgifter. Kända produktnamn förekommer bara för att produkterna används allmänt, inte för att beskriva någon verklig organisation. Se [Om datan](../../README.md#om-datan--allt-är-fiktivt).

## Om rollen

| Uppgift | Värde |
| --- | --- |
| Titel | Systemtekniker bagage |
| Organisation | Verksamheten |
| Enhet eller avdelning | Flygplatssystem |
| Grupp | Bagagesystem |
| Rapporterar till | Gruppchef (Mikael Bergström) |
| Antal i testdatan | 3 |
| Placering | Edsbyn (3) |
| Kostnadsställe | KS-5230 (3) |

## Syfte

Tekniker i gruppen Bagagesystem som installerar, felsöker och underhåller styrsystem och avstämning för bagagehanteringen. Arbetar ofta på plats på flygplatserna, även på flygsidan.

## Huvuduppgifter

- Felsöker och åtgärdar fel i andra linjen, även under pågående trafik
- Installerar och konfigurerar klienter, servrar och utrustning i systemen
- Utför förebyggande underhåll och testar efter ändringar
- Dokumenterar konfiguration i CMDB och åtgärder i ServiceNow
- Går beredskap enligt schema

## Kompetens och krav

- Teknisk utbildning, till exempel YH inom IT eller automation
- Erfarenhet av styrsystem och avstämning för bagagehanteringen
- Körtillstånd för flygsidan, eller förmåga att ta det
- Kunskap om säkerhetsskydd och sekretess
- Säkerhetsprövning och placering i säkerhetsklass 3 enligt säkerhetsskyddslagen (2018:585), med registerkontroll

## Behov av behörighet

### Behörighetspaket i Omada

| Paket | Namn | Typ | Attest | Säkerhetsprövning | Längsta ledtid (dagar) |
| --- | --- | --- | --- | --- | --- |
| PKG-R-BAG | Rollpaket Bagagesystem | Rollpaket | Chef, systemägare och säkerhetschef | Ja | 20 |
| PKG-T-JOUR | Tillägg jour och beredskap | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 15 |
| PKG-T-FLYGSIDA | Tillägg flygsidan | Tilläggspaket | Chef, systemägare och säkerhetschef | Ja | 20 |

Flygplatspaket (PKG-P-EDS, PKG-P-ORE eller PKG-P-BOH) beställs efter placering. Se [behörighetspaket](../../behorighetspaket/README.md).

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
| SYS057 | Styrsystem bagagehantering | Underhållstekniker | Rollbehörighet | OT | 20 | Ja |
| SYS056 | Bagageavstämning (BRS) | Systemadministratör | Rollbehörighet | OP | 15 | Ja |
| SYS050 | Flygplatsdatabas (AODB) | Läsbehörighet | Rollbehörighet | OP | 15 | Ja |
| SYS020 | Applikationsövervakning | Läsbehörighet | Rollbehörighet | SERVER | 2 | Nej |
| FLY015 | Hittegods och försenat bagage | Administratör | Rollbehörighet | SERVER | 2 | Nej |
| FLY009 | Körtillstånd flygsidan | Sökande | Rollbehörighet | SERVER | 2 | Nej |

Administratörsroller används bara med det separata adminkontot (`fornamn.efternamn@swedin.onmicro.flyg`), som checkas ut via CyberArk.

Gruppen Bagagesystem flyttades från IT-avdelningen till verksamheten (avdelning Flygplatssystem). Rollpaketet och behörigheterna är oförändrade, men grundpaketet för IT ersätts av verksamhetens grundbehörigheter.

**Längsta ledtid:** 20 arbetsdagar. Chefen beställer senast 22 arbetsdagar före startdatum (ledtid plus två dagar för attest), och säkerhetsprövningen startas redan när anställningen är klar.

## IT-verktyg

| Verktyg | Behov |
| --- | --- |
| Licens | Microsoft 365 E5 – fullständiga skrivbordsappar, Copilot-tillägg kan beställas (i testdatan: Microsoft 365 E5 (3)) |
| Utrustning | Bärbar dator för PLC-programmering (Lenovo ThinkPad P16s) och tjänstemobil |
| MFA | FIDO2-säkerhetsnyckel (i testdatan: FIDO2-säkerhetsnyckel (3)) |
| Mobiltyp i testdatan | iOS (2), Android (1) |
| Microsoft 365 | Outlook, Teams, OneDrive, SharePoint och intranät, Excel och Power BI |
| Externa appar | EXT002 Leverantörsportal bagage, EXT015 Kartplattform för flygplatsen |
| SaaS-tjänster | – |
| Ärenden och beställningar | ServiceNow (it.swedin.flyg) och Omada (omada.swedin.flyg) |

## Åtkomst

### Konton

| Konto | Behov |
| --- | --- |
| Användarkonto | `fornamn.efternamn@swedin.flyg` i Entra ID |
| Adminkonto | Ja för den som har administratörsroll (1 av 3 i testdatan har ett), med Entra ID P1 |
| Villkorlig åtkomst | MFA alltid, kompatibel enhet krävs för Microsoft 365, FIDO2 krävs för adminkonton |

### Nätverk och NAC

| Enhet | Nivå i PortWarden NAC | Regel | Krav |
| --- | --- | --- | --- |
| Dator | 4 – Användare och enhet | NAC-02 (CLIENT-OP) | Kompatibel enhet, dator- och användarcertifikat, 802.1X |
| Tjänstemobil | 3 – Hanterad enhet | NAC-05 (MOBIL) | Enhetscertifikat från Intune och kompatibel enhet |
| Adminkonto via hoppserver | 5 – Privilegierad | NAC-01 (MGMT) | Allt på nivå 4 plus SG-Adm-konton och FIDO2 |

Zoner som rollen behöver nå: MOLN, OP, OT, SERVER. Se [nätverkszoner](../../sakerhet/README.md) och [PortWarden NAC](../../sakerhet/PortWarden_NAC.md).

### Distansarbete

I testdatan: Nej (3). VPN-profil: – (3). Rollen arbetar på plats.

### Fysisk åtkomst (passerkort)

- Kontor
- Terminal landsida
- Säkerhetsbegränsat område (luftsida)
- Flygsida och manöverområde
- Tekniska utrymmen

Säkerhetsbegränsat område kräver godkänd bakgrundskontroll och utbildning i luftfartsskydd. Flygsidan kräver körtillstånd (FLY009) för den som kör fordon.

### Säkerhetsskydd

Rollen kräver placering i säkerhetsklass 3, säkerhetsprövning och registerkontroll innan personen får tillgång till säkerhetsskyddade system eller utrymmen. I testdatan: Säkerhetsklass 3 (3); registerkontroll: Genomförd (3). Se [säkerhetsprövning](../../sakerhetsprovning/).

## Personer med rollen i testdatan

| ID | Namn | E-post |
| --- | --- | --- |
| P104 | Mohamed Abdullahi | mohamed.abdullahi@swedin.flyg |
| P106 | Krzysztof Kowalski | krzysztof.kowalski@swedin.flyg |
| P108 | Anna Sundqvist | anna.sundqvist@swedin.flyg |

