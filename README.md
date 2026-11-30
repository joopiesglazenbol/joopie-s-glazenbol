# Joopie's Glazenbol

Een spel waarin een vriendengroep per ronde de uitslagen van wedstrijden voorspelt (thuis, gelijk of uit), met quoteringen, jokers, seizoenen en een eeuwige ranglijst. De site staat op www.joopiesglazenbol.nl.

## Bestanden

| Bestand | Wat het is |
| --- | --- |
| `index.html` | De hele site: een React-app die zonder build-stap in de browser draait. |
| `logo.png` | Logo, gebruikt als favicon en als plaatje bij het delen van de link. |
| `database.rules.json` | De beveiligingsregels voor de Firebase Realtime Database. |
| `BEVEILIGING.md` | Stappenplan om de beveiliging (eigen accounts per speler) te activeren. |

## Publiceren

Zet `index.html` en `logo.png` samen op de webserver. Meer is niet nodig.

## Firebase instellen (nieuwe installatie)

1. Maak een gratis project aan op https://console.firebase.google.com.
2. **Realtime Database** → Database maken (locatie: Europa).
3. **Authentication** → Aan de slag → bij **Sign-in method** zowel **Anoniem** als **E-mailadres/wachtwoord** inschakelen.
4. **Realtime Database** → **Regels** → plak de inhoud van `database.rules.json` → Publiceren.
5. **Projectinstellingen** → Algemeen → kopieer de **Web API Key**.
6. Vul bovenaan `index.html` de database-URL (`FIREBASE_DB_URL`) en de API-key (`FIREBASE_API_KEY`) in.
7. Open de site en ga naar het tabblad **Organisator**. De eerste speler die je toevoegt, wordt automatisch organisator. Log daarna in als die speler.

Een bestaande installatie overzetten naar de nieuwe beveiliging? Volg dan `BEVEILIGING.md`.

## Hoe de data is opgebouwd

| Onderdeel | Inhoud | Wie mag lezen / schrijven |
| --- | --- | --- |
| `players`, `organizers` | Namen van spelers en organisatoren | iedereen / organisatoren |
| `seasons`, `rounds`, `settings` | Seizoenen, rondes met wedstrijden en uitslagen | iedereen / organisatoren |
| `roundMeta` | Deadline per ronde, gebruikt door de databaseregels | iedereen / organisatoren |
| `predictions/<ronde>/<speler>` | Voorspellingen | eigen voorspelling altijd, die van anderen na de deadline / alleen de speler zelf vóór de deadline, organisatoren altijd |
| `accounts`, `uidToPlayer`, `admins` | Koppeling tussen spelernaam en Firebase-account | zie `database.rules.json` |
| `playerPins` | Oude pincodes van vóór de overstap | alleen organisatoren |

## Bekende beperking

`index.html` bevat al gecompileerde code (`React.createElement`). De oorspronkelijke JSX-broncode staat niet in deze repository. Heb je die nog (bijvoorbeeld in het Claude-gesprek waarin de app is gemaakt), zet hem er dan bij. Dat maakt aanpassen een stuk eenvoudiger.
