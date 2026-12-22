# Giggle Home

Statische Webseite für GitHub Pages mit 92 Produkten: alle 69 öffentlich gelisteten Etsy-Artikel von GigglingHome und 23 bei KDP als Live bestätigte Taschenbücher. Katalogabgleich: 22. Dezember 2026. Impressum und Datenschutzhinweise sind über die separate rechtliche Website verlinkt.

## Katalogabgleich vom 22.12.2026

Alle 69 Etsy-IDs und sieben Spreadshop-Motive waren bereits enthalten. Fünf weitere Taschenbücher sind bei KDP live und auf Amazon erreichbar. Die Cover unter `assets/products/<ASIN>.jpg` stammen aus folgenden Quellen.

- B0HW68DN2L und B0HVYS1WBG aus den A+-Vergleichsbildern 05 und 08 in `amazon_a_plus/christmas-en-v01`
- B0HVRNGVQR und B0HVQWR3VH aus den deutschen Junior- und Teenage-Rebels-Umschlägen in `giggle-rebels`. Der Amazon-Titel der deutschen Teenage-Ausgabe verwendet „Giggle Friend“.
- B0HKWMMGV8 aus `Cover-DE-rainbow-v2.pdf` vom 22.12.2026. Diese ältere Ausgabe hat eine eigene ASIN neben B0HM32BWGN.

## Vorschau

`index.html` im Browser öffnen. Dafür ist keine Installation erforderlich. Die Produktdaten werden aus `products.js` geladen, sodass auch die lokale Datei funktioniert. Alle Bilder und Schriftarten werden lokal aus diesem Projekt geladen. Die Schriftlizenzen liegen unter `assets/fonts/`; die Herkunft der lokalisierten Produktbilder ist in `assets/products/sources.json` dokumentiert.

## Enthalten

- Produktwelten Punk for Kids und Kids
- Unterkategorien Malbücher, T-Shirts / Clothing und Poster
- Suche, Sortierung, kombinierbare Filter und Ergebniszähler
- Direkte Produktlinks zu Amazon oder Etsy, je nach Anbieter
- Responsive Darstellung und Tastaturbedienung
- Keine erfundenen Preise: Aktuelle Preise und Verfügbarkeit stehen im jeweiligen Shop

Die Zuordnung zu den Produktwelten ist ein redaktioneller Vorschlag. Originaltitel wurden teilweise für die Anzeige gekürzt. Produktbeschreibungen sind kurze redaktionelle Texte. Kalender, digitale Poster und regionale Shirt-Varianten sind enthalten. KDP-Entwürfe und unveröffentlichte ältere Ausgaben werden nicht gelistet.

## Auf GitHub Pages veröffentlichen

1. Neues GitHub-Repository erstellen.
2. Den gesamten Inhalt dieses Ordners einschließlich `.github/workflows/pages.yml` und `.nojekyll` in das Repository übernehmen. `index.html` muss in dessen Wurzel liegen.
3. Den Hauptbranch `main` nennen.
4. In Settings → Pages → Build and deployment die Quelle **GitHub Actions** wählen.
5. Nach dem nächsten Push oder einem manuellen Start des Workflows wird die Seite veröffentlicht.

Repository: https://github.com/sxram/giggle-home · Webseite: https://www.gigglehome.de/. Vor Veröffentlichung vollständige rechtliche Angaben ergänzen und die Produktauswahl sowie die Bildverwendung prüfen. Der Hinweis „Designvorschau“ auf der Seite macht den aktuellen Entwurfsstand sichtbar.

## Produkte ergänzen

`products.json` ist die zentrale Produktliste. Der vorhandene GitHub-Workflow erzeugt daraus vor jeder Veröffentlichung automatisch `products.js`. Für eine lokale Vorschau nach Datenänderungen ebenfalls `products.js` neu erzeugen:

```sh
python3 scripts/prepare_site.py
```

Jedes Produkt hat diese Felder:

```json
{
  "id": "eindeutige-produkt-id",
  "title": "Produktname",
  "description": "Kurze Beschreibung",
  "image": "https://… oder assets/bild.jpg",
  "world": "kids",
  "category": "books",
  "format": "Paperback",
  "url": "https://www.amazon.com/dp/…",
  "shop": "Amazon"
}
```

`world`: `kids` oder `punk`. `category`: `books`, `clothing`, `posters`, `digitalposters`, `calendar` oder `printables`. `books` umfasst Mal- und Mitmachbücher; `calendar` den Etsy-Wandkalender. `isNew: true` kennzeichnet die redaktionell ausgewählten Neuheiten; `verifiedOn` dokumentiert den letzten Abgleich.

## Dynamischer Katalog auf einer statischen Seite

Die Website kann statisch bleiben, während ihre Produktliste regelmäßig neu erstellt wird. Empfehlung:

1. Etsy: Aktive Angebote mit der offiziellen Etsy Open API abrufen. Dafür braucht es eine eingerichtete Etsy-App, einen API-Zugang und die Shop-ID. Zugangsdaten ausschließlich in GitHub Secrets speichern, niemals im Browsercode. Alle Seiten der API-Ergebnisse abrufen und nur nach vollständigem erfolgreichem Import den Katalog ersetzen. Die Kategorisierung sollte über feste Regeln oder bestätigte Zuordnungen erfolgen.
2. Amazon/KDP: Zunächst eine redaktionell gepflegte Liste mit ASINs, Titeln und eigenen Coverdateien nutzen. Das einmalige Auslesen der Autorenseite hat im Browser funktioniert; daraus ergibt sich keine Zusage für einen stabilen automatischen Import. Eine geeignete offizielle Amazon-Datenanbindung müsste separat nach Zugang und Nutzungsbedingungen geprüft werden.
3. GitHub Actions: Nach eingerichtetem Import kann ein geplanter Lauf die Daten z. B. täglich einlesen und die Seite direkt neu veröffentlichen. Bei Importfehlern bleibt der zuletzt erfolgreiche Stand erhalten. Der vorhandene Workflow veröffentlicht aktuell nur bei Änderungen oder manuellem Start; ein Zeitplan ist noch nicht aktiviert.

So bleibt die Seite schnell und ohne eigenen laufenden Server. Ein CMS wäre die nächste Option, wenn Produkte lieber in einer Oberfläche statt in einer Datei gepflegt werden sollen.

## Quellen

- Amazon-Autorenseite: https://www.amazon.com/stores/Stefan-Marx/author/B0HND8DPLK/allbooks
- Etsy-Shop: https://www.etsy.com/shop/GigglingHome
- GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
- Etsy API: https://developers.etsy.com/documentation/reference#operation/findAllActiveListingsByShop

## Prüfung

JavaScript-Syntax geprüft. Im Browser: 26 Produkte beim Start; Punk for Kids 8 Produkte; Punk + Poster 1 Produkt; Suche ohne Treffer zeigt Rücksetzfunktion; Rücksetzen stellt 26 Produkte wieder her. Desktopansicht und 390 Pixel breite Handyansicht geprüft, ohne horizontalen Überlauf. Keine fehlgeschlagenen Bilder bei der Browserprüfung. Externe Bild-URLs können sich künftig ändern.

## Design-Überarbeitung

Navigation mit Amazon-Autorenseite https://amazon.com/author/giggle, originale Giggle-Home- und Rebels-Marken, dezenter durchgehender Papierhintergrund, geschlossene Produktkarten und neue Illustration im Abschlussbereich.

### Bildherkunft

- `assets/giggle-home-logo.png` und `assets/giggle-home-house.png`: vorhandene Markenbilder aus motifs/branding/gigglehome-v05-white-giggle, unverändert übernommen.
- `assets/giggle-punk.png`: Rebels-symbol-master aus dem Rebels-Buch, unverändert übernommen.
- `assets/giggle-home-creative-banner.png`: neu mit der integrierten Bildgenerierung erstellt, Hauslogo und Etsy-Banner als Referenzen.
- `assets/playful-pattern.svg`: dekoratives Hintergrundmuster.

Bildbriefing: Breites handgemaltes Kawaii-Banner auf cremefarbenem Papier; originales orange-blaues, zwinkerndes Giggle-Home-Haus in der Mitte, links ein malender Dumpling mit Malbuch und Buntstiften, rechts ein Dumpling mit T-Shirt sowie ein gerahmtes Fantasiedorf-Poster; keine Schrift, keine zusätzlichen Logos.

## Freigegebene Logo-Farbwelt

Variante 01: Salbei und Koralle mit Creme und dunkelbraunen Konturen. Header, Footer, Haus-Icon und Favicon verwenden die neuen transparenten Dateien `assets/giggle-home-logo-sage-coral.png` und `assets/giggle-home-house-sage-coral.png`. Mit integrierter Bildgenerierung aus dem freigegebenen Farbentwurf erstellt. Briefing: ausschließlich Variante 01 als transparentes einzelnes Logo bzw. Haus-Icon, ohne Beschriftungen und Farbkreise. Ursprüngliche Dateien bleiben erhalten. Das T-Shirt im Einstieg wird größer und mit engerem Bildausschnitt ohne zusätzlichen weißen Rahmen gezeigt.

## Weitere Shoplinks

Der Abschlussbereich verlinkt Etsy, Amazon und Spreadshop. Bei drei am 10.11.2026 im öffentlichen Spreadshop-Katalog bestätigten Motiven (Bedtime for Nobody, Washable Material und Mini Mischief) führt ein zweiter Link direkt zum jeweiligen Spreadshop-Motiv. Der dort angezeigte übersetzte Name für Mini Mischief lautet „Kleiner Schatz“; die Design-ID stimmt mit der dokumentierten Zuordnung überein. Weitere Motive erst nach bestätigter Verfügbarkeit über `spreadshopUrl` ergänzen. Produktkarten verwenden separate Geschwisterlinks, keine ineinander verschachtelten Links.

## Abgestimmte Seitenfarben

Salbei, Koralle, Creme und dunkles Braun ersetzen die lila Akzente. Die Laufzeile hat seitliche Innenabstände. Das Banner wurde mit integrierter Bildgenerierung an die freigegebene Logo-Palette angepasst (Hausdach Koralle, Seiten Salbei, Konturen Braun, übrige Komposition erhalten) und dient zusätzlich als dezenter Einstiegshintergrund. Datei: `assets/giggle-home-creative-banner-sage-coral.png`.

## Lockeres Textband und Häuschen-Icon

Das angehängte Schwarzweiß-Häuschen wurde mit integrierter Bildgenerierung als transparentes Icon mit braunen Linien und korallfarbenem Herz aufbereitet (`assets/happy-house-icon.png`). Briefing: Form und Gesicht des Referenzhauses erhalten, klare Linien, kein Hintergrund. Es ersetzt die Sterne im Einstieg und im hellen pfirsich-cremefarbenen Textband. Dessen Texte nutzen gemischte Groß-/Kleinschreibung und Baloo 2. Der transparente Schriftzug `assets/made-for-little-rebels.png` wurde aus dem Giggle-Home-Logo-Stil abgeleitet, mit dem exakten Text „made for little rebels ↗“, Creme, Salbei, Koralle und braunen Konturen.

## Aktualisierte Icons

Das bestätigte Häuschen ohne rotes Herz ist als `assets/happy-house-no-heart.png` in Einstieg und Textband eingebunden. Das Punk-Icon `assets/giggle-punk-coral.png` erhält ausschließlich korallfarbene Haare, farblich passend zum Hausdach; Gesicht und Linien bleiben wie zuvor. Bearbeitet mit integrierter Bildgenerierung mit dem Briefing, nur die Haarfüllung anhand des korallfarbenen Hausdachs zu ändern und Form, Gesicht und Transparenz zu erhalten.

## Etsy-Poster und Kalender vollständig

Am 10.11.2026 wurden alle 13 Artikel der Etsy-Shopkategorie „Poster“ und der eine Artikel aus „Calendar“ erfasst. Der Katalog enthält jetzt 34 Produkte: 13 Bücher, 7 Shirts, 13 Poster und 1 Kalender. Frühere digitale Poster-Beispiele sind durch die Auswahl aus „Poster“ ersetzt; „Poster-Digital“ wurde nicht importiert. Die Originaltitel und Shopkategorien bleiben als sourceTitle/sourceSection dokumentiert. Einige Originaltitel innerhalb der Shopkategorie „Poster“ erwähnen noch „Digital Download“; die Auswahl richtet sich ausdrücklich nach der vom Nutzer angegebenen Shopkategorie. Der Kalender besitzt einen eigenen Filter und ist in der Vorauswahl sichtbar.

## Deutsch / English

Die DE/EN-Auswahl im Header übersetzt Seitentexte, Filter, Suche, Sortierung, Shoplinks, Alternativtexte und Produktbeschreibungen. Buchtitel bleiben als Originaltitel erhalten; die tatsächliche Ausgabe (German/English/Spanish edition) steht in der Beschreibung. Die englische Kalenderbezeichnung ist separat hinterlegt. Marken-Schriftzüge und die englischen Sprüche im Bildband bleiben unverändert. Die Wahl wird ausschließlich über `?lang=de` bzw. `?lang=en` in der Adresse festgehalten und ist damit teilbar; es wird kein Browser-Speicher verwendet. Ein Sprachwechsel erhält die aktiven Filter und den Suchtext.

## Cache-sichere Veröffentlichungen

Vor jedem Deployment erzeugt `scripts/prepare_site.py` die Produktdaten und versieht die CSS-/JavaScript-Verweise im HTML mit inhaltsbasierten Versionskennungen. Dadurch lädt Safari nach Updates neue Dateien, statt neue HTML-Bedienelemente mit alten Skripten oder Produktdaten zu kombinieren. Bei lokalen Änderungen denselben Vorbereitungsschritt ausführen.

## QR-Karte im Fußbereich

`assets/giggle-home-qr.png` und `.svg` enthalten die Zieladresse `https://www.gigglehome.de/?source=qr`. Die SVG-Druckversion ist auf 32 mm mit vier Modulen weißem Rand angelegt; die PNG ist hochauflösend. Das Haus-Maskottchen begrüßt Besucher unabhängig von der Herkunft bei jedem Laden der Seite mit einem sieben Sekunden langen Hüpfen am unteren Bildschirmrand. Es fängt keine Klicks ab, verschwindet vollständig und bleibt bei reduzierter Bewegung aus. Der QR-Parameter kennzeichnet lediglich den Link und löst keine Sonderansicht aus. Keine Popups, Weiterleitung oder zusätzliche Analyse bzw. eigene Speicherung der Herkunft. Sprachwechsel erhalten den Parameter. Die ursprünglichen QR-Druckdateien ohne Parameter bleiben als frühere Chat-Downloads erhalten.

## Einheitliche Pfeile auf iOS

Sichtbare Navigations-, Produkt- und Downloadpfeile sind inline SVG mit currentColor statt Unicode-Emoji. Auch beim Sprachwechsel erzeugte Texte werden vor der Ausgabe umgewandelt. So behalten die Pfeile Form und Textfarbe auf dem iPhone. Der Pfeil im gezeichneten Marken-Schriftzug bleibt Teil des Bildes.

## Vollständige Markenbilder in den Kategoriekarten

Die Karte „Punk for Kids“ nutzt das bestätigte Social-Profilbild mit Gesicht und „giggle punk“-Schriftzug (`assets/giggle-punk-wordmark-square.png`). Die Karte „Kids“ zeigt das passende Haus mit zweizeiligem „Giggle Home“-Schriftzug (`assets/giggle-home-wordmark-square.png`). Das Hausmotiv wurde per integrierter Bildgenerierung mit Haus- und Profilbild als Referenzen erstellt: quadratisches Markenbild, bestehendes Haus oben, darunter Giggle in Creme und Home in Salbei mit braunen Konturen auf Elfenbein.

## Neues Shirt – 11.11.2026

„Another Mess in a Different Kitchen“ ergänzt Punk for Kids / Clothing und die redaktionelle Vorauswahl. Etsy-Artikel 4615170253 wurde als öffentlich bestätigt. Die Karte verwendet das unveränderte, vollständig sichtbare weiße Gelato-Produktmockup als lokale WebP-Datei (`assets/another-mess-kids-shirt.webp`), mit deutscher und englischer Kurzbeschreibung und direktem Etsy-Link. Ein Spreadshop-Link folgt erst nach dort bestätigter Veröffentlichung. Aktueller Umfang: 35 Produkte, davon 8 Shirts.

## Digitale Malbücher auf Etsy

Am 13.11.2026 alle sieben Artikel der Etsy-Shopkategorie „Coloring Books“ (section_id=60429003) übernommen. Die Kategorie „Malbücher zum Ausdrucken“ / „Printable coloring books“ zeigt reguläre Produktkarten mit Originalbildern und direkten Etsy-Artikellinks. Als digitaler Download gekennzeichnet, mit deutschen und englischen Beschreibungen; Suche, Sortierung, Weltfilter und Ergebniszähler funktionieren wie bei den übrigen Produkten. Die Originaltitel und Shopkategorie sind als sourceTitle/sourceSection dokumentiert. Gesamtumfang: 42 Produkte.

## Gesamtabgleich Etsy und KDP – 17.11.2026

Aktueller Umfang: **75 Produkte**, davon 16 Bücher, 14 Shirt-Artikel einschließlich separater regionaler Angebote, 13 gedruckte Poster, 22 digitale Poster, 9 digitale Malbücher und 1 A4-Wandkalender. Die vorstehenden datierten Abschnitte dokumentieren frühere Bearbeitungsstände.

Quellen: öffentlicher Etsy-Shop (beide Katalogseiten, 59 Artikel; Shopkategorien Coloring Books 9, Poster 13, Kids T-Shirts 14, Poster-Digital 22, Calendar 1) und angemeldetes KDP-Bücherregal (alle drei Seiten). Veröffentlicht sind Punk Crew (B0HRQ1Y14Y), Junior Rebels (B0HRSVLGH1) und A Year of Adventures 2027 (B0HPLP58W4). Young Rebels ist weiterhin ein Taschenbuchentwurf und wird nicht angeboten. Bei Junior Rebels gilt die Altersangabe 5–10 aus dem aktuellen KDP-Titel; ältere lokale Metadaten nennen noch 6–10.

Neu ergänzt: drei Punk-Shirts (Crossing the Red Paint, City Kid Attacked by Snacks, Sounds of Play), Junior Rebels und Punk Crew als Etsy-PDF, die bisher fehlenden drei Dumpling-Shirt-Varianten und sämtliche digitalen Poster. Letztere besitzen einen eigenen Filter und sind als Download ohne physischen Versand gekennzeichnet. Das Amazon-Jahresabenteuer steht als Paperback unter den Büchern, getrennt vom Etsy-Wandkalender. Keine festen Preise übernommen.

Einstieg mit Junior-Rebels-Cover, aktualisierte DE/EN-Texte, neue redaktionelle Vorauswahl, Neu-Badges und Sortierung „Neuheiten zuerst“. Lokale WebP-Titelbilder aus vorhandenen Originaldateien; Etsy-Karten verwenden die öffentlich sichtbaren Shopbilder. Druckcover können bei laufenden KDP-Revisionen zeitversetzt zur Shopvorschau wechseln.

Prüfung: 75 eindeutige IDs, JavaScript-Syntax, Produkt-/Kategorieanzahlen, DE/EN-Wechsel mit aktivem Filter, Junior-Rebels-Suche (zwei Formate), Neuheiten-Sortierung sowie mobile Ansicht mit 390 Pixeln ohne horizontalen Überlauf. Neue und geänderte Bilddateien auf Abruf und Bildlesbarkeit geprüft. QR-Dateien mit Punk-Symbol bleiben erhalten.

## Young Rebels und Etsy-Neonvorschauen – 17.11.2026

Young Rebels ergänzt: Amazon-Taschenbuch B0HRX2B1KY (KDP-Bücherregal: Live, eingereicht am 17.11.2026) und Etsy-Sofortdownload 4619348944 (aktiv, A4 und US Letter, 40 Motive plus Bonus-Finale). Die fünf Malbuchangebote Giggle Friends, Rebels, Punk Crew, Junior Rebels und Young Rebels verwenden die am 17.11.2026 veröffentlichten quadratischen Neon-Hauptbilder. Eigene lokale WebP-Dateien (1000 × 1000 Pixel) vermeiden veraltete Etsy-Thumbnails. `imageShape: "square"` setzt ausschließlich diese Produktkarten auf eine quadratische Bildfläche und erhält das vollständige Motiv. Die Amazon-Ausgabe verwendet das aktuelle separate Frontcover.

## Spreadshop-Abgleich – 17.11.2026

City Kid Attacked by Snacks (Design 328b063c60300064) wurde im vorhandenen Spreadshop gigglehome veröffentlicht; Status „Veröffentlicht“ im Partnerbereich bestätigt. Die bestehenden Produktkonfigurationen (Kinder T-Shirt, Kinder Premium Bio T-Shirt, Kinder Basecap) wurden beibehalten. Zusätzlich sind Crossing the Red Paint (328b063a45495bb4), Sounds of Play (328b045726fff8d3) und Another Mess in a Different Kitchen (328a23da2a2c8fde) mit den zugehörigen bestehenden Produktkarten verknüpft. Der öffentliche Shop-Katalog bestätigt diese Designs.

Die drei bisherigen Spreadshop-Verweise für Bedtime for Nobody, Washable Material und Mini Mischief wurden auf die aktuell öffentlich verwendeten englischen Design-URLs gebracht; Mini Mischief heißt dort Little Mischief, die Design-ID 32786a2a4e11374d ist unverändert. Insgesamt sieben Spreadshop-Verweise, weiterhin 77 Produktkarten; keine doppelten Etsy-/Spreadshop-Karten. `spreadshopVerifiedOn` dokumentiert den Abgleich. Nicht veröffentlichte Designs erhalten keinen Shop-Link.

## Katalogabgleich – 18.11.2026

85 Produktkarten: 68 aktive Etsy-Angebote und 17 im KDP-Bücherregal als Live bestätigte Taschenbücher. Etsy wurde über beide Katalogseiten und die Posterkategorie geprüft, KDP über alle drei Bücherregalseiten. Unveröffentlichte ältere KDP-Ausgaben bleiben ausgeschlossen. Der öffentliche Spreadshop-Katalog enthält weiterhin dieselben sieben bereits verknüpften Design-IDs; keine neuen Spreadshop-Karten oder Verweise erforderlich. Die Prüfdatumsfelder wurden aktualisiert. Der KDP-Abgleich bestätigt den Veröffentlichungsstatus; die öffentliche Amazon-Verfügbarkeit wurde nicht erneut einzeln geprüft.

Acht neue Etsy-Angebote: City Kid Attacked by Snacks, Mini Mischief, Snack Pistols und Sounds of Play, jeweils als gedrucktes Poster und als separater Download. IDs Druck: 4620498998, 4620499846, 4620491297, 4620499446; IDs Download: 4620487199, 4620493584, 4620493202, 4620492742. Originaltitel und Shopkategorien sind dokumentiert; eigene lokale Kopien der bestätigten Etsy-Hauptbilder und deutsche/englische Kurzbeschreibungen ergänzen die Karten. Keine festen Preise übernommen.

Kategorieumfang: 17 Bücher, 14 Clothing-Angebote, 17 Druckposter, 26 Downloadposter, 10 digitale Malbücher und 1 Kalender. Katalogzahlen und Stand sind in DE/EN aktualisiert. Nur lokal aktualisiert; kein Push oder Deployment.

Prüfung: 85 eindeutige Produkt-IDs und direkte Hauptlinks, Pflichtfelder und Kategorien, lokale Bilddateien, identische JSON-/Browserdaten sowie JavaScript-Syntax geprüft. Browser: alle acht neuen Bilder mit 800 Pixeln geladen, Snack-Pistols-Suche über drei Formate, Druck-/Downloadfilter, Punk-Weltfilter und DE/EN-Wechsel bei aktiver Suche/Filter geprüft. Desktop und 390-Pixel-Mobilansicht ohne horizontalen Überlauf; keine JavaScript-Konsolenfehler. Direkte Etsy-Artikelseiten waren im Recherchebrowser teilweise durch die Geräteprüfung gesperrt; der angemeldete Safari-Zugriff auf das neue City-Kid-Druckposter funktionierte. Alle acht Artikel waren im öffentlichen Shop aktiv sichtbar.

## Lokale Inhalte und rechtliche Links – 22.11.2026

Alle 67 bisher externen Produktbildquellen einschließlich des Hero-Covers wurden lokal übernommen. `products.json`, `products.js` und HTML laden keine Bilder von Amazon oder Etsy mehr. Die bisher verwendeten elf Schriftdateien der drei Familien Baloo 2, DM Sans und Space Grotesk liegen zusammen mit den OFL-Lizenzen lokal unter `assets/fonts/`. Beim Anzeigen werden keine Google-Fonts-Verbindungen hergestellt. Neue Produktbilder künftig ebenfalls nach `assets/` übernehmen; externe Bildadressen nicht wieder als Laufzeitquellen eintragen.

Der Seitencode verwendet weder Cookies noch Local Storage oder Session Storage. Die Sprachwahl bleibt über den vorhandenen URL-Parameter teilbar. Das Häuschen erscheint ohne gespeicherte Besuchskennung bei jedem Laden, sofern reduzierte Bewegung nicht aktiviert ist. Die Referrer-Richtlinie ist `no-referrer`.

Im Footer sind Impressum (`https://impressum.stefanmarx.de/`) und Datenschutz (`https://impressum.stefanmarx.de/datenschutz/`) in DE/EN und auf Mobilgeräten erreichbar. Die Datenschutzhinweise im separaten Projekt `../legal-pages` gelten nun ausdrücklich auch für die Produktseite. GitHub Pages protokolliert laut eigener Dokumentation Besucher-IP-Adressen zu Sicherheitszwecken; deshalb wird keine vollständige Datenfreiheit behauptet.

Bei der Veröffentlichung beide Projekte gemeinsam berücksichtigen, damit die verlinkten Datenschutzhinweise zur ausgelieferten Produktseite passen. Diese Änderungen wurden zunächst lokal vorbereitet, nicht veröffentlicht.

## Teenage Rebels ergänzt – 10.12.2026

Das Taschenbuch **Giggle Friends: Teenage Rebels** wurde im KDP-Bücherregal als „Live“ bestätigt (ASIN B0HT6QY1YN); die öffentliche Amazon.com-Produktseite ist erreichbar. Die Etsy-Veröffentlichung **Teen Punk Coloring Book Printable PDF, A4 & US Letter** ist im aktiven Shop sichtbar (Listing 4632147484). Die Angebote sind getrennte Produkte: Paperback bei Amazon und digitales Malbuch bei Etsy.

Die Website enthält jetzt 87 Produktkarten: 69 aktive Etsy-Artikel und 18 Live bestätigte KDP-Taschenbücher. Die aktuelle Rubrik Malbücher zum Ausdrucken zählt 11 Etsy-Angebote. Beide Neuheiten sind als Neu markiert und erscheinen in der kuratierten Vorauswahl zuerst. Das neue Cover ist auch im Einstieg zu sehen; die Etsy-Karte nutzt das quadratische Hauptbild, die Amazon-Karte das freigegebene Frontcover. Die Bilder stammen aus den aktuellen Dateien des Teenage-Rebels-Projekts.

Katalogzahlen, Stand und DE/EN-Neuheitentexte sind aktualisiert. Nur lokal aktualisiert; kein Push oder Deployment.
