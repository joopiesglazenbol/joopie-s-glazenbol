# Beveiliging activeren

Deze versie van de site geeft elke speler een eigen Firebase-account. Spelers merken daar weinig van: ze kiezen nog steeds hun naam en typen hun pincode. Het verschil is dat Firebase nu controleert wie je bent, en dat de databaseregels (`database.rules.json`) afdwingen:

- pincodes zijn niet meer leesbaar voor bezoekers of spelers;
- een speler kan alleen zijn eigen voorspelling opslaan, en alleen vóór de deadline (of als de organisator de ronde heeft heropend);
- voorspellingen van anderen zijn pas leesbaar na de deadline;
- alleen organisatoren kunnen rondes, uitslagen, seizoenen, spelers en instellingen wijzigen;
- niemand kan zichzelf tot organisator maken.

Er wordt geen bestaande data gewijzigd of verwijderd. De overstap voegt alleen nieuwe onderdelen toe (`accounts`, `uidToPlayer`, `admins`, `roundMeta`, `security`).

## Stappen (in deze volgorde)

### 1. Inloggen met e-mail/wachtwoord aanzetten in Firebase
Firebase-console → **Authentication** → **Sign-in method** → **E-mailadres/wachtwoord** inschakelen en opslaan.
Laat **Anoniem** ook aan staan: bezoekers die niet zijn ingelogd gebruiken dat nog om de stand te bekijken.

### 2. Zelf een extra backup maken
Firebase-console → **Realtime Database** → tabblad **Gegevens** → menu met de drie puntjes → **JSON exporteren**. Bewaar dat bestand.

### 3. De nieuwe `index.html` (en `logo.png`) publiceren
Zoals je de site nu ook bijwerkt. Op dit moment werkt alles nog zoals voorheen.

### 4. De overstap uitvoeren (als organisator)
1. Log in op de site als organisator.
2. Ga naar het tabblad **Organisator**. Bovenaan staat een rood blok **Beveiliging activeren (eenmalig)**.
3. Klik **Backup maken en beveiliging activeren**. Er wordt eerst automatisch nog een backup gedownload.
4. Spelers zonder pincode, of met pincode `0000`, krijgen een nieuwe willekeurige pincode. Die zie je in de afsluitende melding. **Schrijf ze op**, ze worden daarna niet meer getoond. Alle andere spelers houden hun huidige pincode.
5. Je wordt uitgelogd. Log opnieuw in met je eigen pincode.

### 5. Direct daarna: de nieuwe databaseregels zetten
Firebase-console → **Realtime Database** → tabblad **Regels** → vervang alles door de inhoud van `database.rules.json` → **Publiceren**.

Doe dit meteen na stap 4. Pas na deze stap zijn de pincodes echt afgeschermd.

### 6. Controleren
- Log in als een gewone speler en sla een voorspelling op. Dat moet werken.
- Spelers die al ingelogd waren, moeten één keer opnieuw inloggen.

## Terugdraaien
Als er iets misgaat: zet bij **Regels** de oude regels terug en publiceer de oude `index.html`.

```json
{ "rules": { ".read": "auth != null", ".write": "auth != null" } }
```

Omdat er niets is gewijzigd of verwijderd, werkt de oude versie dan gewoon weer. In het uiterste geval kun je de backup uit stap 2 terugzetten via **JSON importeren**.

## Goed om te weten
- **De oude pincodes** blijven in de database staan (`playerPins`), maar zijn na stap 5 alleen nog leesbaar voor organisatoren. Wil je ze helemaal kwijt, verwijder dan na een paar weken het onderdeel `playerPins` via de Firebase-console.
- **Pincode wijzigen** (slotje bij Spelers): Firebase staat niet toe dat je vanuit de browser het wachtwoord van iemand anders wijzigt. De speler krijgt daarom een nieuw account met de nieuwe pin, en het oude account verliest al zijn rechten. In de lijst bij Authentication blijven daardoor oude accounts staan. Dat kan geen kwaad.
- **4 cijfers is kort.** Firebase blokkeert tijdelijk na te veel foute pogingen, maar met een langere pincode (6 cijfers) ben je veiliger.
- **Organisatoren** kunnen alle voorspellingen zien, ook vóór de deadline. Dat is nodig voor het overzicht "Nog niet ingevuld". Speelt een organisator zelf mee, dan blijft dat een kwestie van vertrouwen.
- **De regels controleren niet de inhoud** van een voorspelling, bijvoorbeeld of iemand twee jokers inzet. Ze controleren wel wie schrijft en wanneer.
- **De interne e-mailadressen** (`speler-…@joopiesglazenbol.nl`) worden nooit gebruikt om mail te sturen.
