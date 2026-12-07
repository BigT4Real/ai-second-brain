---
name: naar-pdf-document
description: "Gebruik bij 'Maak hier een pdf van' of elke vraag om een nieuwe PDF te maken van dit gesprek, tekst, Markdown of afbeeldingen. Levert Markdown plus PDF in vaste huisstijl. Bestaande PDF's bewerken of uitlezen: pdf-skill."
---

# Naar PDF-document (Markdown + PDF)

Trigger: "Maak hier een pdf van" en varianten ("zet dit in een pdf", "maak er een pdf van", "pdf hiervan"). "Hier" betekent de inhoud van het huidige gesprek, tenzij de gebruiker een bestand, geplakte tekst of afbeeldingen aanwijst.

Doel: een bron omzetten naar één helder document, in twee vormen: een Markdown-bestand (om te kopiëren) en een verzorgde PDF in de vaste huisstijl hieronder.

Niet voor bestaande PDF's samenvoegen, splitsen, uitlezen, formulieren invullen of OCR: daarvoor is de pdf-skill (of pdf-bewerken).

## Werkwijze

1. **Bron bepalen en lezen.**
   - Dit gesprek (standaard bij "hier"): neem de uitkomsten, beslissingen, stappen, code en open punten mee, niet het heen-en-weer.
   - Afbeeldingen: open elke afbeelding met Read, in de volgorde van het artikel. Opeenvolgende screenshots overlappen vaak, neem overlappende tekst maar één keer op.
   - Geplakte tekst of `.md`-bestand: lees het volledig. Herschrijf alleen wat de gebruiker vraagt; anders behoud je de inhoud en zet je enkel de opmaak recht.
2. **Taal en schrijfregels.** Schrijf in de taal van de bron tenzij de gebruiker iets anders vraagt (bij een gesprek: de taal van het gesprek). Geen em-streepjes (gebruik komma, punt of haakjes), geen emoji, en vermijd opgeblazen AI-taal zoals "delve", "leverage", "robust", "seamless", "game-changer", "unlock", "it's worth noting".
3. **Inhoud uitwerken.** Bij afbeeldingen van een artikel: vat samen in eigen woorden, neem alle voorbeelden, stappen, commando's, tabellen en cijfers mee, geef de bron en datum bovenaan, en neem geen lange letterlijke passages over. Bij eigen tekst of een gesprek: behoud de inhoud.
4. **Hiaten melden, niet invullen.** Afgekapte regels, onleesbare tekst en niet-ondersteunde elementen worden niet aangevuld. Vermeld ze in het document met een korte opmerking en in de eindmelding. Verzin nooit commando's of cijfers.
5. **Structuur.** Titel, korte intro met bron, genummerde hoofdstukken, en een slothoofdstuk "Aandachtspunten" met wat de lezer zelf moet controleren (afgekapte tekst, niet-geverifieerde cijfers, veiligheidsrisico's). Laat dat slothoofdstuk weg als er niets te controleren valt.
6. **Markdown schrijven** met Write naar een `.md`-bestand. Gebruik alleen: `#`, `##`, `###`, genummerde en `-` lijsten, tabellen met `|`, codeblokken met drie backticks, `**vet**`, `` `code` `` en `---`. Dat zijn de elementen die de huisstijl vastlegt.
7. **PDF bouwen** met Python en reportlab (platypus), exact volgens de huisstijl hieronder. Deze skill heeft geen meegeleverd script: schrijf de bouwcode op het moment zelf en voer ze rechtstreeks uit. Wijzig of vul de huisstijl niet aan, tenzij de gebruiker dat vraagt.

   ```bash
   python3 -c "import reportlab" || pip install reportlab --break-system-packages
   python3 - <<'EOF'
   # bouwcode volgens de huisstijl: leest document.md, schrijft document.pdf
   EOF
   ```

8. **Controleren.** Zet de PDF om naar PNG (`pdftoppm -r 50 -png document.pdf pg`) en bekijk minstens de eerste en een middelste pagina op afgekapte tabellen, afgekapte coderegels, lelijke afbreking, zwarte blokjes en lege pagina's.
9. **Leveren.** Stuur beide bestanden met SendUserFile (display attach). Sluit af met twee tot drie zinnen: wat erin staat, welke hiaten de gebruiker zelf moet nalopen, en de paden van de bestanden. Overschrijf nooit een bestaand bestand zonder backup.

## Huisstijl

### Pagina

| Instelling | Waarde |
|---|---|
| Formaat | A4 staand |
| Marges | links en rechts 20 mm, boven en onder 18 mm |
| Tekstbreedte | 170 mm |
| PDF-titel (metadata) | tekst van de eerste `#`-kop, anders "Document" |

### Kleuren

| Naam | Hex | Gebruik |
|---|---|---|
| Inkt | `#1f2430` | lopende tekst, H2, lijsten, tabelcellen, code |
| Accent (indigo) | `#4f46e5` | H1, H3, achtergrond tabelkop |
| Gedempt | `#6b7280` | voettekst |
| Codeachtergrond | `#f3f4f6` | codeblokken en inline code |
| Tabelraster | `#d1d5db` | lijnen in tabellen |
| Zebrarij | `#f9fafb` | tabelrijen afwisselend wit en deze kleur |
| Scheidingslijn | `#e5e7eb` | `---` |

### Typografie

| Element | Lettertype | Grootte / regelafstand (pt) | Kleur | Ruimte voor / na (pt) |
|---|---|---|---|---|
| Lopende tekst | Helvetica | 10 / 14,5 | inkt | 0 / 6 |
| H1 (`#`) | Helvetica-Bold | 22 / 27 | accent | 0 / 6 |
| H2 (`##`) | Helvetica-Bold | 15 / 19 | inkt | 14 / 6 |
| H3 (`###`) | Helvetica-Bold | 12 / 16 | accent | 10 / 4 |
| Lijstitem | Helvetica | 10 / 14,5 | inkt | 0 / 3 |
| Tabelcel | Helvetica | 8,5 / 11,5 | inkt | - |
| Tabelkop | Helvetica-Bold | 8,5 / 11,5 | wit | - |
| Code | Courier | 8,5 / 11 | inkt | - |
| Voettekst | Helvetica | 8 | gedempt | - |

### Elementen

- **Lijsten:** inspringing 14 pt, opsommingsteken op 3 pt. Teken `•` voor `-`-lijsten, nummer met punt (`1.`) voor genummerde lijsten.
- **Vet en inline code:** `**vet**` wordt Helvetica-Bold. `` `code` `` wordt Courier op codeachtergrond `#f3f4f6`.
- **Codeblok:** één cel van 170 mm breed, achtergrond `#f3f4f6`, binnenmarge 8 pt links en rechts, 6 pt boven en onder, 6 pt witruimte erna. Regels breken niet vanzelf af: houd elke regel onder 90 tekens en breek langere regels zelf af.
- **Tabel:** de eerste rij is de kopregel (wit vet op accent) en herhaalt zich op elke nieuwe pagina. Rijen afwisselend wit en `#f9fafb`, raster 0,4 pt `#d1d5db`, inhoud bovenaan uitgelijnd, binnenmarge 4 pt boven en onder, 8 pt witruimte na de tabel. Zet celinhoud in een Paragraph, zodat tekst binnen de cel afbreekt.
- **Kolombreedtes** (samen 170 mm): 2 kolommen 38 + 132 mm. 4 kolommen met een smalle nummer- en cijferkolom 8 + 85 + 14 + 63 mm. Anders gelijk verdeeld, tenzij een smalle kolom (nummer, cijfer, datum) meer ruimte geeft aan de tekstkolommen.
- **Scheidingslijn** (`---`): volle breedte, 0,6 pt, `#e5e7eb`, 6 pt ruimte boven en onder.
- **Voettekst** op elke pagina, 10 mm boven de onderrand: links (op 20 mm) de documenttitel, rechts uitgelijnd op 190 mm "Pagina N".

### Technische regels

- Escape `&`, `<` en `>` in alle tekst voor die in een reportlab-Paragraph gaat (`xml.sax.saxutils.escape`), en zet pas daarna vet en inline code om.
- De standaardlettertypes kennen alleen westerse tekens (Windows-1252). Pijlen, vinkjes, emoji en Unicode sub- of superscript tonen als zwarte blokjes: vervang ze door gewone tekens (bijvoorbeeld `->`).

## Wat deze skill niet doet

- Bestaande PDF's samenvoegen, splitsen, uitlezen, formulieren invullen of OCR (gebruik de pdf-skill of pdf-bewerken).
- Geen Word, PowerPoint of Google Docs (gebruik docx, pptx, google-workspace).
- Geen wandschema's om af te drukken (gebruik printable-reference-poster).
- Geen Obsidian-notitie in de chat (gebruik obsidian-notitie).
