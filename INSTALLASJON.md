# Claude Browser — Installasjonsguide for Chromebook

## Hva du trenger
- En Chromebook med internettilgang
- En gratis GitHub-konto (github.com)
- En Anthropic API-nøkkel (console.anthropic.com) for Claude AI-chat

---

## Steg 1 — Last opp filene til GitHub Pages (gratis hosting)

1. Gå til **github.com** og logg inn (eller lag en gratis konto)
2. Klikk **"New repository"** (den grønne knappen)
3. Gi den navnet `claude-browser`
4. Huk av **"Public"** og klikk **"Create repository"**
5. Klikk **"uploading an existing file"** (lenken midt på siden)
6. Dra og slipp disse 4 filene/mappene inn:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - Mappen `icons/` (med begge PNG-filene inni)
7. Bla ned og klikk **"Commit changes"**

---

## Steg 2 — Slå på GitHub Pages

1. Gå til **Settings** (tannhjulet øverst på repository-siden)
2. Bla ned til seksjonen **"Pages"** i venstremenyen
3. Under **"Source"**, velg **"Deploy from a branch"**
4. Velg **"main"** og **"/ (root)"**, klikk **"Save"**
5. Vent ca. 1–2 minutter
6. Du vil se en grønn boks med URL-en din:
   **https://[ditt-brukernavn].github.io/claude-browser**

---

## Steg 3 — Installer på Chromebook som app

1. Åpne Chrome på Chromebooken din
2. Gå til URL-en du fikk i Steg 2
3. Øverst til høyre i adressefeltet vil du se et **"Installer"-ikon** (en skjerm med en pil ned)
4. Klikk på det og velg **"Installer"**
5. Claude Browser dukker nå opp i app-skuffen din (launcher) som en ekte app!

### Alternativ installasjonsmåte
- Klikk på de tre prikkene (⋮) øverst til høyre i Chrome
- Velg **"Lagre og del"** → **"Opprett snarvei"**
- Huk av **"Åpne som vindu"** og klikk **"Opprett"**

---

## Steg 4 — Legg til API-nøkkel for Claude AI

1. Åpne Claude Browser
2. Klikk på **chatboble-ikonet** øverst til høyre
3. Du blir bedt om å skrive inn din Anthropic API-nøkkel
4. Gå til **console.anthropic.com**, logg inn og kopier nøkkelen din
5. Lim den inn i dialogboksen — nøkkelen lagres lokalt på Chromebooken din

> **Tips:** API-nøkkelen lagres i nettleserens lokale lagring og forlater aldri Chromebooken din til andre enn Anthropic.

---

## Steg 5 — Sett som standardapp (valgfritt)

For å åpne Claude Browser automatisk:
1. Høyreklikk på app-ikonet i app-skuffen
2. Velg **"Pin to shelf"** for rask tilgang fra oppgavelinjen
3. I ChromeOS-innstillinger kan du sette Chrome til å åpne spesifikke sider ved oppstart

---

## Funksjoner

| Funksjon | Beskrivelse |
|---|---|
| **Nett-søk** | Søkeresultater fra web med kildevisning |
| **Bilder-fane** | Bildesøk relatert til søket ditt |
| **SNL-fane** | Resultater fra Store norske leksikon |
| **Wikipedia-fane** | Norsk og engelsk Wikipedia |
| **Claude svar** | AI-generert svar på norsk om søket ditt |
| **Claude chat** | Full chatsamtale med Claude AI |
| **Faner** | Flere faner som en vanlig nettleser |
| **Offline-støtte** | Grunnleggende funksjonalitet uten nett |

---

## Problemer?

**Ser ikke installer-ikonet?**
→ Siden må lastes over HTTPS (GitHub Pages gjør dette automatisk)

**Claude AI svarer ikke?**
→ Sjekk at API-nøkkelen er riktig. Logg inn på console.anthropic.com og lag en ny nøkkel.

**Siden laster ikke?**
→ GitHub Pages kan ta 5–10 minutter første gang. Prøv igjen litt senere.

---

*Claude Browser er laget med Claude AI og er ment som et personlig verktøy for læring og utforskning.*
