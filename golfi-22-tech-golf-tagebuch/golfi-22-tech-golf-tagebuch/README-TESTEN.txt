AdventureGolf – Testversion 11 (Build 1.0.4)

INSTALLATION UNTER WINDOWS / EXPO GO
1. ZIP-Datei vollständig in einen neuen Ordner entpacken, z. B. Dokumente\AdventureGolf-Testversion-11.
2. Den entpackten Ordner öffnen. App.js, package.json und package-lock.json müssen direkt dort sichtbar sein.
3. In die Explorer-Adressleiste oben `powershell` schreiben und Enter drücken.
4. In PowerShell ausführen:

   npm install

5. Wenn npm install ohne Fehler beendet ist, ausführen:

   npx expo start -c

6. Den QR-Code mit Expo Go auf dem Handy scannen. PC und Handy müssen im selben WLAN sein.

WICHTIG
- Diese ZIP enthält Quellcode und Assets, aber absichtlich keinen node_modules-Ordner. `npm install` richtet die Pakete passend zur package-lock.json ein.
- Reinhardshausen hat 12 ausdrücklich gekennzeichnete Musterbahnen. Namen und Par-Werte (Gesamt-Par 44) sind Testdaten, keine offiziellen Platzdaten.
- Edersee bleibt bei 18 Bahnen und Gesamt-Par 63.
- Die Daten beider Anlagen werden getrennt gespeichert. Rundenpakete tragen nun die Anlagenkennung; Pakete der jeweils anderen Anlage werden beim Import abgewiesen. Ältere Pakete ohne Kennung werden nur akzeptiert, wenn die Lochanzahl zum aktuell ausgewählten Platz passt.
- Die Datumsangabe der alten Scorekarte akzeptiert z. B. `26.5.27` und normalisiert auf `26.05.2027`. Für die Eingabe wurde eine normale Tastatur gewählt, damit der Punkt auf Android zuverlässig erreichbar ist.
- Die automatische Foto-/OCR-Erkennung benötigt weiterhin einen eigenen API-Schlüssel unter Mehr → Einstellungen. Ohne Schlüssel bleibt die manuelle Erfassung mit Foto-Vorlage nutzbar.
- Wetterabruf benötigt eine Internetverbindung und einen verfügbaren Wetterdienst.
- Die App wurde in dieser Umgebung erfolgreich für Android und iOS mit Expo/Metro gebündelt (jeweils 988/989 Module). Auch `npm ls --depth=0` ist ohne fehlende direkte Abhängigkeiten durchgelaufen. Das ist kein nativer Store-Build und ersetzt keinen Test auf dem tatsächlichen Handy.
