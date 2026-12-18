# IF & IT Dartturnier 🎯🎄

Turnier-App für das Weihnachts-Dartturnier der Abteilungen Informatik (IF) und Informationstechnik (IT).

**Live:** https://klauskirnbauerHTL.github.io/Dartturnier/

## Funktionen
- Spieler einzeln oder als Liste eintragen (max. 64)
- Automatische Rastergröße: 16er, 32er oder 64er (unter 9 Spielern 8er/4er)
- Freilose werden gleichmäßig über den Baum verteilt, es treffen nie zwei Freilose aufeinander
- Animierte Auslosung mit Dartpfeil, Terminal-Log und Sound
- K.-o.-Turnierbaum: Sieger anklicken oder Legs eintragen, Rückgängig-Funktion
- Automatische Verteilung der Spiele auf 1 bis 8 Dartscheiben
- Beamer-Modus mit „Jetzt an den Boards“, nächsten Spielen, Ergebnissen und Fortschritt
- Siegerehrung mit Pokal und Feuerwerk
- Speichert alles lokal im Browser (localStorage), Sicherung per JSON-Export/Import
- Druckansicht des Turnierbaums (A3 quer)

Tipp: Die App in einem zweiten Browser-Tab am Beamer öffnen, sie läuft dort automatisch mit.

Alles steckt in einer einzigen `index.html`, ohne Server und ohne Build-Schritt.
