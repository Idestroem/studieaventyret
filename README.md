# Studieäventyret – Vasatiden (beta 1.5)

En statisk studieapp för webbläsare. Inga konton, ingen databas, ingen installation.

## Funktioner
- Quiz med slumpad frågeordning **och** slumpade svarsalternativ vid varje ny omgång.
- Upp till 12 frågor per omgång; frågebanken kan byggas ut i `data/vasatiden.js`.
- Para ihop begrepp och förklaringar, provfrågor med stödord.
- Svensk uppläsning via webbläsarens talsyntes (röster varierar mellan enheter).
- Fem färgteman, valfri glittereffekt och frivilliga, lugna rörelsepauser.
- Val och provsvar sparas lokalt i webbläsaren.

## Publicera med GitHub Pages
1. Skapa ett nytt **publikt** repository på GitHub, exempelvis `studieaventyret`.
2. Ladda upp **innehållet** i denna mapp till repositoryts rot: `index.html`, `style.css`, `app.js`, `data/`, `.nojekyll` och `README.md`.
3. Öppna **Settings → Pages** och välj **Deploy from a branch**, branch `main`, folder `/ (root)`. Spara.
4. När publiceringen är klar hittar du länken under Pages, normalt `https://DITT-NAMN.github.io/studieaventyret/`.

**Obs:** GitHub Pages-webbplatsen blir offentlig. Lägg inte upp elevuppgifter, personuppgifter eller lärarens originalmaterial. Innehållet är fristående övningsfrågor.

## Testa lokalt
Öppna `index.html` via en lokal webbserver (t.ex. `python -m http.server 8000` i mappen och sedan `http://localhost:8000`). Filerna använder vanliga script-taggar och fungerar ofta också direkt från disk.

## Nästa steg
Flytta frågebanken till ett generellt ämnesformat, utöka antalet frågor och testa på telefon/surfplatta. Ingen server eller AI-nyckel behövs för denna beta.

## Version 3.0 – Ämnesvärldar

Öppna index.html eller kör `python -m http.server 8000` i projektmappen. Publicera filerna i repots rot på GitHub Pages. Ingen byggprocess behövs.

Nya ämnen: skapa en datafil med questions (q, a, c, why), exams (q, points) och matchPairs (begrepp, förklaring). Lägg till script före subjects.js i index.html och registrera ämnet i subjects.js. Minst fem matchningspar behövs. Fritextsvar lagras per ämne; Vasatidens tidigare lagringsnyckel bevaras. Aktiviteterna är förenklade modeller, inte anatomiskt exakta simuleringar.

## 3.1 – Magiska ämnesvärldar (testversion)
Ny portalstartsida, CSS-kompass och organbilder bredvid befintliga pedagogiska SVG-modeller. Grafikpaketet är en lågupplöst prototyp. JavaScript-syntax kontrollerad; webbläsartest blockerat av testmiljön.

## 3.2 – En sammanhängande äventyrsvärld
Gemensamt designsystem i adventure.css, med nytt standardtema Äventyr. Tidigare sparade färgval respekteras; välj Äventyr i Inställningar för den nya mörka spelstilen. Ämnesspecifika bakgrunder och accentfärger, omarbetade quiz-, matchnings-, prov-, aktivitets- och resultatpaneler. Befintliga frågebanker är oförändrade. Svalget har lagts till i matens resa. Grafikpaketet från 3.1 återanvänds, med samma upplösningsbegränsningar. JavaScript-syntax kontrollerad; webbläsartest blockerat av miljön.

## 3.2.1 – Visuell putsning
Fast Äventyrstema; tidigare färgval ignoreras. En illustration per aktivitetssteg. Hjärtat, lungorna och blodkropparna animeras direkt som bilder. Matens resa och urinblåsans steg behåller den förenklade SVG-modellen för pedagogisk tydlighet.

## 3.2.2 – Matens magiska resa
Ny interaktiv SVG-modell med åtta steg, markerat organ och lysande matpartikel. Övriga övningar och frågebanker oförändrade.

## 3.2.3 – Kroppens magiska reningsverk
Ny SVG för urinblåsans steg med njurar, urinledare, urinblåsa och animerade partiklar. Övriga steg och frågebanker oförändrade.

## 3.3 – HD Edition
Nya WebP-bilder. Interaktiva SVG-modeller bevarade.

## 3.3.1
- Removed white background from human body portal; preserved original artwork.
