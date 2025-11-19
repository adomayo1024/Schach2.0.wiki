# UC-1
- Titel: Spiel starten
- Akteure: Benutzer, System
- Ziel: Benutzer wie ein Schachspiel starten
- Auslöser: Benutzer klickt auf Spiel starten
- Vorbedingung: Der Benutzer befindet sich im Menü
- Nachbedingung: Der Benutzer befindet sich am Anfang eines Schach Spiels
- Erfolgsszenario:
   1. Das System zeigt Hauptmenü an [(Main-Menu)](https://github.com/adomayo1024/Schach2.0/blob/43933663ab15d827659fb3aabe6fd82c6270adc9/docs/png/Schach-Main-Menue.png)
   2. Der Benutzer klickt auf Spiel starten
   3. Das System startet ein Schachspiel
   4. Das System zeigt das Schachbrett mit der Startposition an []()
- UserStories: US-1

---

# UC-2
- Titel: Spiel beenden
- Akteure: Benutzer, System
- Ziel: Ein laufenden Spiel zu beenden um nicht mehr weiter zu spielen
- Auslöser: Beenden Button klicken
- Vorbedingung: Ein Spiel wurde gestartet und wurde noch nicht beendet
- Nachbedingung: Der Benutzer befindet sich im Hauptmenü
- Erfolgsszenario:
   1. Das System zeigt das laufenden Spiel an
   2. Der Benutzer klickt auf "Spiel beenden" 
   3. Das System beendet das Spiel
   4. Das System zeigt das Hauptmenü an [(Main-Menu)](https://github.com/adomayo1024/Schach2.0/blob/43933663ab15d827659fb3aabe6fd82c6270adc9/docs/png/Schach-Main-Menue.png)
- UserStories: US-2

---

# UC-3
- Titel: Spiel speichern
- Akteure: Benutzer, System
- Ziel: Ein Spiel zu speichern, um es später weiter zu spielen
- Auslöser: Speicher Button klicken
- Vorbedingung: Ein spiel wurde gestartet und noch nicht beendet
- Nachbedingung: Das Spiel wurde gespeichert und beendet
- Erfolgsszenario: 
   1. Das System zeigt das laufende Spiel
   2. Der Benutzer klickt auf "Spiel speichern" 
   3. Das System speichert das Spiel
   4. Das System beendet das Spiel
   5. Das System zeigt das Hauptmenü an [(Main-Menu)](https://github.com/adomayo1024/Schach2.0/blob/43933663ab15d827659fb3aabe6fd82c6270adc9/docs/png/Schach-Main-Menue.png)
- UserStories: US-3, US-2

---

# UC-4
- Titel: Spiel laden
- Akteure: Benutzer, System
- Ziel: Ein gespeichertes Spiel laden um dort weiter zuspielen
- Auslöser: Spiel laden Button klicken
- Vorbedingung: Ein Spiel wurde vorher gespeichert
- Nachbedingung: Der Benutzer befindet sich im Spiel an der stelle wo es gespeichert wurde
- Erfolgsszenario: 
   1. Das System zeigt das Hauptmenü an [(Main-Menu)](https://github.com/adomayo1024/Schach2.0/blob/43933663ab15d827659fb3aabe6fd82c6270adc9/docs/png/Schach-Main-Menue.png)
   2. Der Benutzer klickt auf spiel laden
   3. Das System zeigt alle gespeicherten Spiele an
   4. Der Benutzer klickt auf eines der Spiele
   5. Das System löscht das gespeicherte Spiel
   6. Das System startet ein Schachspiel, mit der Ausgangsposition von dem gespeicherten Spiel
   7. Das System zeigt das Spiel an
- User Stories: US-4, US-10

## UC-4.a
- Titel: Keine gespeicherten Spiel
- Grund: Es wurden noch keine Spiele vorher gespeichert
- Einsprungs Punkt: 2
- Ablauf:
  1. Das System zeigt eine Nachricht an das es keine gespeicherten Spiele gibt
  2. Der Benutzer klickt auf den zurück Button
  3. Das System zeigt das Hauptmenü an [(Main-Menu)](https://github.com/adomayo1024/Schach2.0/blob/43933663ab15d827659fb3aabe6fd82c6270adc9/docs/png/Schach-Main-Menue.png)
---

# UC-5

