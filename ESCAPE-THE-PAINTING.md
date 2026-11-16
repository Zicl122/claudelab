# Das rätselhafte Museum: Escape the Painting

Episode 01 · Saal 06 · Diego Velázquez, *Las Meninas* (1656)

Ein begehbares 3D-Escape-Game im Browser. Das Spiel ist auf Deutsch, mit Untertiteln und optionaler Sprachausgabe. Sie sind nach Schließung in Saal 06 eingeschlossen und haben 45 Minuten Zeit, bis die Alarmanlage scharf schaltet. In dieser Zeit lösen Sie fünf Kalibrierungen einer erfundenen Installation und das Finale. Jede Kalibrierung verlangt mindestens zwei echte Bildbeobachtungen und eine begründete Handlung im Raum.

## Starten

- **Datei:** `escape-the-painting.html` (eine einzige Datei, das Gemälde ist eingebettet)
- **Lokal:** Datei im Browser öffnen. Ein lokaler Server ist nicht nötig.
- **Online-Abhängigkeiten:** Three.js r128 von cdnjs und Schriften von Google Fonts. Ohne Three.js oder WebGL startet ein vereinfachter 2D-Modus mit denselben Rätseln.

## Steuerung

| Aktion | Tastatur/Maus | Touch |
|---|---|---|
| Gehen | W A S D oder Pfeiltasten, Shift schneller | Stick links |
| Umsehen | Maus ziehen | Wischen |
| Interagieren, Aufheben, Abstellen | E oder Klick | Tippen oder „Interagieren“ |
| Notizen, Hinweis, Pause/Zurück | N, H, Esc | Buttons oben rechts |

## Ablauf

| # | Kalibrierung | Beobachtungen im Bild | Handlung im Raum |
|---|---|---|---|
| 1 | Der unsichtbare Standpunkt | Blick des Malers, verdeckte Leinwand, Spiegel, Fluchtpunkt, Blicke nach vorn | Auge im Grundriss platzieren und begründen, dann im projizierten Lichtkreis stehen |
| 2 | Woher kommt das Licht? | Licht auf der Infantin, Fensterwand, Gegenlicht in der Tür, dunkle Deckenhalterungen | Lichtquellen am Lichtpult bestimmen, dann die Stehleuchte durch den Saal tragen und richtig aufstellen |
| 3 | Bilder im Bild | Rückwandbilder, Santiago-Kreuz, Maler bei der Arbeit | Die zwei passenden von vier Mythentafeln in die leeren Rahmen hängen und deuten |
| 4 | Wer ist wer? | Kniende Hofdame, Witwentracht, Fuß auf dem Hund, Maribárbola | Fünf Figuren an der Besetzungstafel benennen (Namen nach Palomino, 1724) |
| 5 | Die Tiefe des Raums | Fußlinien, Überschneidung, Größe | Vier Kulissen mit Bildausschnitten in der Tiefe auf Bodenmarken stellen |
| Finale | Der Blick zurück | – | Zurück in den Lichtkreis, Schlussfrage, Tür öffnet sich, Saal verlassen |

Weitere Funktionen:
- Hinweise in fünf Stufen pro Schritt, per Taste, Button oder nach längerer Untätigkeit. Sie kosten keine Zeit.
- Notizen getrennt nach Beobachtung, Deutung, Kontext und Fiktion.
- Strittige Deutungen werden alle akzeptiert und eingeordnet: wen der Spiegel zeigt, warum die Mythen dort hängen, wer am Ort des Betrachters steht.
- Pause mit Lautstärke, Ton aus, Sprachausgabe, Untertiteln, reduzierter Bewegung und abschaltbarem Zeitlimit.
- „Fortsetzen“ über `localStorage`.
- Alarm-Bildschirm bei 00:00.

## Quellen und Lizenzen

- **Gemälde:** Diego Velázquez, *Las Meninas*, 1656, Museo del Prado, Madrid. Die Reproduktion stammt aus Wikimedia Commons und ist gemeinfrei: [Datei „Las Meninas, by Diego Velázquez, from Prado in Google Earth.jpg“](https://commons.wikimedia.org/wiki/File:Las_Meninas,_by_Diego_Vel%C3%A1zquez,_from_Prado_in_Google_Earth.jpg). Eingebettet ist sie auf 1280 × 1473 Pixel skaliert. Bildausschnitte (Kulissen, Besetzungstafel) sind als solche gekennzeichnet. Das Bild selbst ist nicht verändert.
- **Kunstgeschichtliche Angaben:**
  - Identifizierung der Figuren nach Antonio Palomino (1724).
  - Rückwandbilder als Kopien von Juan Bautista Martínez del Mazo nach Rubens (*Pallas und Arachne*) und Jordaens (*Apollo und Pan*).
  - Santiago-Kreuz nach 1659 ergänzt.
  - Deutungen von Michel Foucault (1966), John Searle (1980) sowie Joel Snyder und Ted Cohen (1980).
- **Mythen:** nach Ovid, *Metamorphosen*.
- **Ton:** Alle Geräusche werden im Browser per WebAudio erzeugt. Es gibt keine Fremdaufnahmen.
- **Fiktion:** Saal 06, Installation, Projektor, Leuchte, Tafeln, Kulissen und Alarmfrist sind erfunden. In echten Museen bleiben Notausgänge jederzeit benutzbar.

## Teststatus

Automatisiert getestet in Headless-Chromium (Playwright, Software-WebGL), mit echten Tastatur-, Maus- und Touch-Eingaben:
- Kompletter Durchlauf aller fünf Kalibrierungen und des Finales bis zum Abschlussbildschirm.
- Falsche Antworten und Platzierungen geben Rückmeldung, ohne den Fortschritt zu blockieren.
- Alarm bei 00:00, Pause friert den Timer ein, „Fortsetzen“ nach dem Neuladen.
- Touch-Stick auf einem simulierten iPhone 13.

Nicht getestet: echte Mobilgeräte und GPUs, die Qualität der Sprachausgabe auf verschiedenen Systemen sowie Screenreader.

## Grenzen

- **Keine Videoclips:** Alle Übergänge sind Kamerafahrten in Echtzeit.
- **Sprachausgabe:** Die Stimme kommt vom Browser. Ohne deutsche Stimme bleiben nur die Untertitel.
- **2D-Modus:** Er ersetzt die Handlungen im Raum durch Auswahlfragen.
- **Debug-Zugang:** `window.__etp` ist ein Debug- und Testzugang (Zustand lesen, Kapitel springen). Er hat keinen Einfluss auf normales Spielen.
