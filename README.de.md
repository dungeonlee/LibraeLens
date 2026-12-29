<p align="center">
  <img src="docs/icon.png" width="176" alt="Librae Lens-Symbol">
</p>

<h1 align="center">Librae Lens</h1>

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · **Deutsch**

---

　　Librae Lens ist ein Bildbetrachter für macOS. Fotos finden, ansehen, zwei nebeneinander stellen, bis zu vier gleichzeitig vergleichen, zu Favoriten hinzufügen, löschen und umbenennen – alles in einem Fenster, ohne zwischen Finder und Vorschau hin und her zu springen.

　　Kein Internet, kein Konto. KI-Prompts und Generierungsdaten, die in Bildern stecken, werden nur auf deinem Mac gelesen und angezeigt.

## Die Fotowand im Detail

<p align="center"><img src="docs/screenshots/picw.png" width="960" alt="Die Fotowand: Hoch- und Querformate und hohe Bilder in ihren echten Seitenverhältnissen"></p>

　　Hübsche Fotos müssen nicht in ordentliche kleine Quadrate geschnitten werden. Die Fotowand ordnet sie in einem Masonry-Layout mit gleich breiten Spalten und ihren echten Seitenverhältnissen an: Jedes Bild kommt in die gerade kürzeste Spalte. Querformat, Hochformat und sehr hohe Bilder bleiben unbeschnitten, wie sie sind.

　　Auch wenn das Fenster den ganzen Bildschirm füllt, bleibt die Wand ordentlich: Wird das Fenster oder die Vorschau-Seitenleiste breiter oder schmaler, ordnet sie sich von selbst neu. Kurz mit der Maus verweilen, dann erscheint der Dateiname; ↑/↓ läuft in der aktuellen Spalte, ←/→ folgt der Listenreihenfolge. Mit gedrückter ⌘ scrollen oder auf dem Trackpad die Finger zusammenziehen ändert die Spaltenbreite; der Regler in der unteren Leiste kann das auch.

　　Reisefotos, Porträts, Bildschirmfotos durcheinander? Jedes Bild behält sein eigenes Verhältnis, und die Fotosuche wird kein Hindernislauf.

## Fotos finden: Schluss mit dem Suchen in Ordnern

<p align="center"><img src="docs/screenshots/llq.png" width="860" alt="Der Browser von Librae Lens: links Ordner und Favoriten, in der Mitte die Fotos"></p>

　　In der Seitenleiste stehen Favoriten, Bilder, Downloads, Schreibtisch und deine Laufwerke. Eigene Ordner ziehst du hinein, um sie hinzuzufügen, und wieder heraus, um sie zu entfernen. Der Knopf „⍰ Tastenkürzel“ ganz unten listet die praktischen Kürzel auf – ein Blick genügt, wenn du eins vergessen hast.

　　Beim Öffnen der App landest du direkt im Browser: links Orte und Favoriten, in der Mitte die Bilder, rechts die Vorschau. Die Adressleiste oben teilt den Pfad in Abschnitte – ein Klick springt hin; im Feld am Ende kannst du einen Pfad einfügen. Oben rechts sitzen drei kleine Knöpfe: Doppelansicht, Vergleichsmodus und Vorschau-Seitenleiste. ⌘R schaltet den Infobereich um, ⇧⌘P die Vorschau-Seitenleiste.

## Vergleichsmodus: bis zu vier Fotos fürs genaue Hinsehen – mit den Zahlentasten

　　Keine Lust, eine Serie einzeln durchzuzoomen? Mit **⌘B** oder **⌥B** startest du den Vergleichsmodus und stellst bis zu vier Fotos nebeneinander. Du kannst auch im Vorschaugitter die passenden Bilder markieren und oben rechts den Waage-Knopf drücken. Der Modus lässt sich aus Browser, Fotowand, Betrachter, Doppelansicht und Vollbild öffnen.

<p align="center"><img src="docs/screenshots/d1.png" width="760" alt="In der Fotowand die Vergleichsbilder auswählen und oben rechts auf den Waage-Knopf klicken"></p>

<p align="center"><img src="docs/screenshots/d2.png" width="900" alt="Vier Fotos im Vergleichsmodus, rechts lassen sich Kandidaten auswählen"></p>

- Zwei Fotos stehen nebeneinander; drei ergeben links ein großes und rechts zwei übereinander; vier bilden ein 2×2-Raster.
- Füllt ein Bild sein Feld nicht aus, rückt es zur mittleren Trennlinie oder zum Mittelkreuz und der freie Platz wandert nach außen.
- Jedes Feld trägt die Marken ①②③④. Mit **1–4** oder einem Klick auf die Marke sperrst du das Feld; Kandidaten ersetzen es dann nicht mehr. Sind alle vier gesperrt und du klickst auf einen Kandidaten, wackeln die Marken als Hinweis.
- Wenn du mit zwei oder mehr markierten Bildern aus dem Browser kommst, bleiben diese oben angeheftet und die übrigen sind vorerst abgedunkelt. Der Schalter oben rechts hebt das auf. Bei nur einem markierten oder keinem Bild dürfen alle Bilder im Ordner Kandidaten sein. Bei großer Auswahl wählst du in der Kandidatenspalte; sind vier Felder belegt, landet ein neues Bild im frei höchsten Feld, gesperrte Felder bleiben unverändert.
- Fahr mit der Maus über ein Foto, dann erscheint unten mittig eine Schnellleiste: Pfeile für vorheriges/nächstes Bild, Favoritenstern, In den Papierkorb, aus dem Vergleich nehmen, 1:1, Infos (⌘R). Bei gesperrten Feldern werden die Pfeile grau.
- ⌘R öffnet außerdem kompakte Info-Karten: Auflösung, Megapixel, Größe, Aufnahmedaten oder KI-Daten, jeweils in den nach außen zeigenden unteren Ecken, damit sie die Marken nicht verdecken. Prompts stehen nicht hier, sondern im Infobereich der Einzelansicht.
- Zoom und Verschieben laufen gemeinsam; im Vergleichsmodus zoomt das Mausrad immer. Doppelklick wechselt wie in der Einzelansicht zwischen 100 % und An Fenster anpassen.
- **⌫** nimmt nur dieses Feld aus dem Vergleich; die Datei wird nicht gelöscht. Fürs richtige Löschen nimm den Papierkorb in der Schnellleiste oder **⌘⌫**.

　　Mit **Esc / Return** verlässt du den Vergleichsmodus. Solange du vergleichst, bleibt der Hintergrund dunkelgrau, auch bei hellem Farbschema.

## Fotos aus der Kamera: die Aufnahmedaten sind auch da

<p align="center"><img src="docs/screenshots/picinfo.png" width="330" alt="Infobereich eines Fotos: Kamera, Objektiv, Brennweite, ISO, Blende, Verschlusszeit und Weißabgleich"></p>

　　Ein Foto ist mehr als seine Pixel. Der Infobereich rechts zeigt, was die Kamera festgehalten hat: Marke und Modell, Objektiv, Brennweite, Kleinbildäquivalent, ISO, Blende, Verschlusszeit, Aufnahmezeitpunkt, Messmethode, Belichtungsprogramm, Belichtungskorrektur, Blitz und Weißabgleich. Dateiformat, Größe, Abmessungen, Megapixel und Farbraum stehen in derselben Spalte.

　　RAW-Dateien gehen auch. Für einen Blick auf die Einstellungen musst du keine andere App mehr öffnen.

## Groß ansehen: Hauptsache, es fühlt sich richtig an

　　Doppelklick auf ein Foto öffnet den Betrachter. Kleine Bilder starten bei 1:1, große werden erst an das Fenster angepasst – das entscheidet er selbst.

- **↑ / ↓**: Vergrößern / Verkleinern.
- **⌘0**: Originalpixel 1:1; **⌘9**: An Fenster anpassen.
- **Doppelklick**: wechselt um die Mausposition herum zwischen 1:1 und dem ganzen Bild.
- **← / →**: vorheriges / nächstes Bild in der Leiste; bei nur einem Bild zoomen diese Tasten.
- **Leertaste**: Datei-Infoplakette ein- oder ausblenden.
- **Esc / Return**: Betrachter verlassen. Fertig mit Schauen? Einfach raus – du musst keinen Schließen-Knopf suchen.

　　Das Mausrad zoomt standardmäßig. Unter **Darstellung ▸ Betrachter-Mausrad** macht das normale Rad das Blättern; hältst du beim Scrollen **⌘** oder **⌥**, wechselt vorübergehend die andere Aktion. Zweifinger-Scrollen auf dem Trackpad folgt derselben Einstellung; Zusammenziehen zoomt immer.

　　Das Radzoom hat eine kleine Macke: Landet das Bild genau bei **100 % Originalpixeln** oder passt es exakt ins Fenster, hält es etwa eine halbe Sekunde an, bevor du weiterrollen kannst. Das gilt in Einzelansicht, Vollbild und Doppelansicht; bei zwei Bildern reicht es, wenn eines seinen Punkt erreicht. Kein Fan davon? Schalte **Darstellung ▸ Haftender Mausrad-Zoom** aus (standardmäßig an). Tastatur, Knöpfe und Pinch-Zoom sind nicht betroffen.

　　**⌥⌘F** wechselt ins Vollbild; nach der Auswahl im Browser öffnet derselbe Kürzel das Foto direkt im Vollbild. **Die mittlere Maustaste** geht auch. Im Vollbild bleibt nur das Foto; fahre mit dem Zeiger an den unteren Rand für die Bedienleiste oder an den rechten für die Bildleiste. Der Dock kann sie nicht verdecken. **⌃⌘F** ist das native Vollbild von macOS, falls du das suchst.

## Doppelansicht: zwei Fotos nebeneinander

<p align="center"><img src="docs/screenshots/st.png" width="860" alt="Doppelansicht: zwei Bilder nebeneinander, eine gemeinsame Bedienleiste unten und eine Vorschauleiste rechts"></p>

　　Mit **⇧⌘D** schaltest du in der Anzeige die Doppelansicht ein und aus; auch über den Knopf oben rechts im Browser oder per Rechtsklick auf zwei markierte Bilder. Zwei Bilder teilen sich ein Fenster, Zoom und Verschieben laufen zusammen; beim Blättern kommt das nächste Paar.

- Jede Seite hat ihren eigenen Favoritenstern und Papierkorb, die nur für dieses Bild gelten.
- Die untere Leiste zeigt zwei Dateinamen: oben das linke Bild, darunter das rechte.
- **Fenster ▸ Doppelansicht** bietet zwei Paarungen:
  - **Hochformat-Paare**: Nur hohe Bilder bekommen ein zweites Bild; Querformate bleiben allein.
  - **Alle Bilder**: Paare bilden, was als Nächstes kommt, egal in welchem Format.

　　In der Doppelansicht funktionieren Vollbild und Diashow weiterhin.

## Diashow: langsam, zufällig, von selbst

　　**Fenster ▸ Diashow** (Start mit **⇧⌘F**) blättert die Fotos für dich weiter. Du kannst auch die Doppelansicht als Diashow laufen lassen und das langsame Zufallsblättern genießen. Wähle 1 / 3 / 5 Sekunden oder trage dein eigenes Intervall ein; abgespielt wird in der aktuellen Reihenfolge oder zufällig. Auch aus dem Vollbild startbar; Esc beendet sie.

## Die KI-Infos in deinen Bildern

<p align="center"><img src="docs/screenshots/ai.png" width="620" alt="KI-Bildinfos: Modell, Schritte, Sampler und Prompt"></p>

　　Wer schon einmal Bilder mit ComfyUI, Stable Diffusion WebUI oder ähnlichen Werkzeugen erzeugt hat, kennt den Schmerz: „Wo war noch gleich der Prompt?“ Stecken die Einstellungen im Bild, listet sie der Infobereich rechts auf: positiver Prompt (mit Kopierknopf), Modell, Schritte, CFG, Sampler, Seed und die derzeit aktiven LoRAs (höchstens drei). Neuere ComfyUI-Sampler-Knoten und LoraManager-Knoten werden ebenfalls gelesen.

　　All das wird nur aus der Datei gelesen – nichts wird verändert, nichts geht ins Internet.

## Drei Ansichten zur Auswahl

- **⌘1 Liste**: eine Zeile pro Bild – praktisch, wenn du den Dateinamen kennst.
- **⌘2 Symbole**: ein Raster mit größeren Vorschaubildern.
- **⌘3 Groß (Fotowand)**: ein Masonry-Layout nach echten Seitenverhältnissen; oben bereits ausführlicher beschrieben.

## Fotos finden, ohne die Tastatur loszulassen

　　Wenn der Browser den Fokus hat, tippe den Anfang eines Dateinamens (Buchstaben oder Ziffern) – bei chinesischen Namen die Pinyin-Anfangsbuchstaben – und die Auswahl springt dorthin und scrollt ins Sichtfeld. Gib etwa `jiu` ein, um zu „九寨沟“ zu kommen. Tippst du weiter denselben Buchstaben, wanderst du durch die Treffer; nach etwa einer Sekunde Pause wird das Präfix gelöscht, und du beginnst neu.

- ⌘A Alles auswählen, F2 Stapelumbenennung
- Mehrere Bilder wählen, um sie gemeinsam auszuschneiden, zu kopieren, zu favorisieren, zu drehen, stapelweise umzubenennen oder in den Papierkorb zu verschieben
- Liste, Symbole und Fotowand unterstützen alle diese Suche per Tastatur

## Aufräumen: direkt in der App, ohne Wechsel

　　Vorweg: „Ausschneiden“ bedeutet hier, eine Datei zu verschieben, nicht ein Bild zu beschneiden.

- **⌘X**: Markierte Bilder werden blass, während sie auf das Einfügen warten. Wechsle in den Zielordner und drücke **⌘V**, um sie dorthin zu verschieben. Danach ist der Ausschneide-Zustand erledigt; **⌘Z** macht einen Fehler rückgängig, **⇧⌘Z** stellt ihn wieder her.
- **⌘C**: Kopieren. Einfügen erzeugt eine weitere Kopie; das Original bleibt.
- Ist nur ein Ordner markiert, legt ⌘V die Bilder in diesem Ordner ab; sonst im aktuellen Ordner.
- Bilder auf einen anderen Ordner ziehen = verschieben; beim Ziehen **⌥** halten = kopieren.
- Mehrere Dateien markieren und **F2** für die Stapelumbenennung; **⌫** verschiebt in den Papierkorb.

　　Mit ⌘X / ⌘C ausgeschnittene oder kopierte Dateien lassen sich auch im Finder einfügen, und aus dem Finder kopierte Bilder kommen direkt zu Librae Lens zurück. Zwischen Librae Lens und QuadCut ist Ausschneiden ein echtes Verschieben; in anderen Apps, die nur Datei-URLs kennen, wird es als Kopie behandelt. Warum, steht in den häufigen Fragen unten.

　　**⌘D** setzt einen Favoriten. Der Abschnitt Favoriten in der Seitenleiste sammelt Favoriten aus verschiedenen Ordnern; dort kannst du browsen, die Doppelansicht nutzen oder in den Vergleichsmodus gehen. Favoriten merken sich den Dateipfad: Verschiebt sich die Datei, verschwindet sie vorübergehend und taucht wieder auf, sobald sie zurückkommt.

## Stapelumbenennung: mehrere auswählen, F2, wie in ACDSee

<p align="center"><img src="docs/screenshots/F2.png" width="780" alt="Das Fenster für Stapelumbenennung, geöffnet mit F2 nach Auswahl mehrerer Fotos"></p>

　　Mehrere Fotos markieren und **F2** drücken – schon werden sie wie in ACDSee stapelweise umbenannt. Die Zahl der `#`-Zeichen bestimmt die Stellenzahl: `Foto###` wird zu `Foto001`, `Foto002`…; `2026-##-Reise` zu `2026-01-Reise`… . Ohne `#` hängt die Nummer am Ende des Namens. Ist ein Name schon belegt, rückt die Nummer weiter, statt eine Datei zu überschreiben.

## Sechs Farbschemata für Abwechslung

<p align="center"><img src="docs/screenshots/s.png" width="309" alt="Die sechs Farbschemata im Menü Darstellung"></p>

　　**Fenster ▸ Darstellung** bietet sechs Schemata: A Aurora matt, B Graphitnacht, C Minze, D Sand, E Blüte, F Editorial. Vier helle und zwei dunkle; ein Klick wechselt die ganze Oberfläche, ohne Neustart. Vollbild und Diashow bleiben immer dunkelgrau, damit ein helles Schema nicht blendet.

## Sieben Sprachen der Oberfläche, mit einem Klick gewechselt

<p align="center"><img src="docs/screenshots/lg.png" width="130" alt="Sprachmenü: Vereinfachtes Chinesisch, Traditionelles Chinesisch, Englisch, Japanisch, Koreanisch, Französisch, Deutsch und Systemeinstellung folgen"></p>

　　Das Menü **Sprache** bietet sieben Sprachen der Oberfläche – Vereinfachtes Chinesisch, Traditionelles Chinesisch, Englisch, Japanisch, Koreanisch, Französisch und Deutsch – plus „Systemeinstellung folgen“. Ein Klick, und Menüs wie Fenstertexte wechseln sofort. Kein Neustart.

## Ein paar Kleinigkeiten

　　**Unterstützte Formate**

　　`JPG / JPEG / JPE / PNG / GIF / BMP / TIFF / HEIC / HEIF / WebP / AVIF / ICO / ICNS / JP2 / PSD / SVG / EXR / HDR`

　　RAW-Kameradateien: `DNG / CR2 / NEF / ARW / RAF / ORF / RW2`

　　**Darstellung und Einstellungen**

- **Darstellung ▸ Ordner beim Start**: immer den Bilder-Ordner öffnen oder den letzten Ordner merken.
- **Darstellung ▸ Betrachter-Mausrad**: ob das normale Rad zoomt oder blättert; **Darstellung ▸ Haftender Mausrad-Zoom**: ob es bei 100 % / An Fenster anpassen eine halbe Sekunde hält. Beides wird gemerkt.
- Als Standard-Bildbetrachter: **Librae Lens ▸ Als Standard-Bildbetrachter festlegen**.
- Das Fenster lässt sich über jede Bildschirmkante hinausziehen; solange ein Stück zum Greifen sichtbar bleibt, springt es nicht zurück.

　　**Cache und Leistung**

　　Ordner durchsuchen und sortieren laufen im Hintergrund. Seitenverhältnisse und Vorschaubilder liegen im lokalen Cache; beim nächsten Besuch desselben Ordners geht es schneller. Ist der Vorschaucache bei 512 MB, fallen alte Einträge heraus; den Cache-Ordner löschen reicht, er baut sich selbst neu auf.

　　Bei RAW-Dateien nutzen die Vorschaubilder der Fotowand zuerst das in der Kamera eingebettete Bild; nur wenn es zu klein ist, wird das ganze Bild dekodiert. JPEG und PNG werden weiterhin komplett gelesen, damit kein unscharfes Mini-Vorschaubild entsteht. Seitenverhältnisse werden parallel gelesen, große Ordner füllen die Wand also schneller.

## Tastenkürzel: diese paar reichen

　　Das meiste gibt es auch in den Menüs. Diese hier haben Librae-Lens-Geschmack:

| Kürzel | Aktion | Kürzel | Aktion |
| --- | --- | --- | --- |
| ⇧⌘D | Doppelansicht | ⌘B / ⌥B | Vergleichsmodus |
| ⇧⌘P | Vorschau-Seitenleiste | ⌘R | Infobereich ein-/ausblenden |
| ⌥⌘F / Mittlere Maustaste | Im Vollbild ansehen | ⇧⌘F | Diashow |
| ⌘D | Favorit / entfernen | F2 | Stapelumbenennung |
| ⌘X / ⌘C / ⌘V | Ausschneiden / kopieren / einfügen | ⌘Z / ⇧⌘Z | Rückgängig / wiederholen |
| ⌥⌘R | Im Finder zeigen | ⌃⌘F | System-Vollbild |

## Falls etwas hakt, schau zuerst hier

　　**Doppelklick öffnet immer noch die Vorschau?**

　　macOS blockiert manchmal das Ändern der Standard-App. Von Hand einstellen: Im Finder mit Rechtsklick auf ein Bild → Informationen einblenden → Öffnen mit → „Librae Lens“ wählen → Alle ändern.

　　**Was passiert mit einem Favoriten, wenn die Datei verschoben wird?**

　　Favoriten merken sich den Pfad. Verschwindet die Datei, wird sie vorübergehend nicht gezeigt, der Eintrag bleibt aber; zurück an ihrem Ort erscheint sie wieder.

　　**Warum wird aus Ausschneiden in Librae Lens im Finder ein Kopieren?**

　　Die Dateiablage von macOS kennt nur Datei-URLs, keine Standardmarke „das ist ausgeschnitten“; der Finder kann nur kopieren / einfügen. Zum Verschieben im Finder nach ⌘C noch ⌥⌘V drücken. QuadCut erkennt die Ausschneiden-Markierung von Librae Lens, deshalb können die beiden Apps Dateien wirklich hin- und herbewegen; außerhalb von Librae Lens wird die ausstehende Aktion als Kopie übergeben, und die abgeblendete Darstellung verschwindet.

　　**Warum hält der Zoom bei 100 % oder An Fenster anpassen kurz an?**

　　Absicht: Bei 100 % Originalpixeln oder genau passender Fenstergröße hält der Radzoom etwa 0,5 Sekunden an, damit du die Hand stillhalten und die Größe genau treffen kannst. Einzelansicht, Vollbild und Doppelansicht machen das alle gleich; in der Doppelansicht reicht es, wenn eines der Bilder seinen Punkt erreicht. Tastatur, Knöpfe und Pinch-Zoom halten nicht an. Kein Fan? **Darstellung ▸ Haftender Mausrad-Zoom** ausschalten.

　　**Die App öffnet einen leeren Ordner?**

　　Unter **Darstellung ▸ Ordner beim Start → Bilder** öffnet sie immer den Bilder-Ordner des Systems; mit „Letztes merken“ kehrt sie dort hin zurück, wo du zuletzt warst.

　　**Wird die Fotowand beim ersten Öffnen eines großen Ordners langsam?**

　　Die Wand wartet nicht, bis alles fertig ist. Das Durchsuchen läuft im Hintergrund, und die Wand misst Seitenverhältnisse und lädt Vorschaubilder unterwegs; mit Cache geht es deutlich schneller. Bilder ohne bekanntes Verhältnis bekommen erst einen 4:3-Platz und ordnen sich neu, sobald das echte Verhältnis da ist. Du kannst schon die Spaltenbreite ändern oder ein Foto per Doppelklick groß öffnen.

## Über

　　GitHub: <https://github.com/dungeonlee/LibraeLens/>

　　**Kostenlose Software · Copyright © 2026 Michael**

　　Librae Lens ist kostenlose Software mit geschlossenem Quellcode.

　　Kostenlos nutzen, und vollständige, unveränderte Kopien dieser Software kostenlos weitergeben – solange dieser Hinweis und das vollständige Programm erhalten bleiben.

　　Ohne schriftliche Erlaubnis des Autors kein Ändern, Dekompilieren, Reverse Engineering, Ableiten eigener Werke oder Bezahlverteilung.

　　Die Software wird „wie besehen“ bereitgestellt, ohne ausdrückliche oder stillschweigende Gewährleistung, einschließlich Marktgängigkeit oder Tauglichkeit für einen bestimmten Zweck.

　　Der Autor haftet nicht für Schäden, die durch Nutzung oder Nichtnutzbarkeit dieser Software entstehen.

---

## Installation

[**Neueste Version herunterladen →**](https://github.com/dungeonlee/LibraeLens/releases/latest)

　　**Systemanforderungen**: macOS 13 Ventura oder neuer, Apple Silicon (M-Serie). Derzeit wird nur die arm64-Version veröffentlicht – die Datei mit `arm64` im Namen ist für Apple Silicon gedacht und **läuft nicht auf einem Intel-Mac**. Prüfe deinen Mac, bevor du herunterlädst.

1. Lade die App herunter und ziehe `LibraeLens.app` in den Ordner „Programme“.
2. Wenn beim ersten Öffnen „LibraeLens ist beschädigt und kann nicht geöffnet werden“ erscheint – das liegt daran, dass die App nicht mit einem Apple-Developer-Zertifikat signiert ist; die App selbst ist in Ordnung. Öffne das Terminal und führe einmal aus:
   ```bash
   xattr -cr /Applications/LibraeLens.app
   ```
   Danach kannst du sie per Doppelklick öffnen. (Erscheint stattdessen „Der Entwickler kann nicht überprüft werden“, gehe zu Systemeinstellungen → Datenschutz & Sicherheit und klicke auf „Trotzdem öffnen“.)
3. Bei der ersten Ausführung musst du LibraeLens unter Systemeinstellungen → Datenschutz & Sicherheit → **Festplattenvollzugriff** aktivieren. Ohne diese Freigabe kann die App nicht auf Schreibtisch, Downloads oder Dokumente zugreifen.
