Welcome to the WBA2SS16KruschReinhardtKlein wiki!

## Gliederung:

1. Problem-Szenario und Konzeption

2. Spezifikation REST Webservice

### Problemszenario:

Dieter wohnt in einer WG und studiert Medieninformatik. In der WG gibt es immer Streitigkeiten was es zu Essen geben soll und was genau für das Essen benötigt wird. Dieter hätte gerne eine Anwendung, die ihm dafür die Möglichkeit bietet Rezepte zu suchen, eine Einkaufsliste zu erstellen und diese Informationen ggf. mit der WG zu teilen.

### Konzeption

Dienstanbieter:

Dienste:

* anlegen neuer Rezepte
* Kommentarfunktion
* Volltextsuche der Gericht-Namen
* Volltextsuche anhand Zutaten
* Filtern der Rezepte nach Preis, Dauer (Zubereitungsdauer und Kochzeit zusammen), Schwierigkeitsgrad
* teilen mit Freunden
* Einkaufsliste anlegen
* Einkaufsliste durch Zutaten der Rezepte erweitern

Dienstnutzer:

Anwendungslogik

* kategorisieren
* favorisieren
* teilen
* abonnieren und Push-Benachrichtigungen erhalten
* eigene Rezepte schreiben
* Rezepte kommentieren, bewerten (Schwierigkeit und Geschmack)
* Einkaufsliste bearbeiten, hinzufügen, löschen

## Spezifikation REST Webservice
| Ressource | Methode | Semantik | content-type (req) | content-type (res) |
| --- | --- | --- | --- | --- |
| Einkaufsliste | GET | Gibt die Lebensmittel aus | text/plain | application/json |
| Einkaufsliste | PUT | Bearbeitet die Lebensmittel | text/plain | application/json |
| Rezept | GET | liefert Zutaten und Beschreibung | text/plain | application/json |
| Rezept | PUT | Rezept aktualisieren, bearbeiten | text/plain | application/json |
| Liste Rezepte | GET | listet alle Rezepte auf | text/plain | application/json |
| Liste Rezept | POST | neues Rezept anlegen | text/plain | application/json |
| Liste Rezept | DELETE | ein Rezept löschen | text/plain | application/json |