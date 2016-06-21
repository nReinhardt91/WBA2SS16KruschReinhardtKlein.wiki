Welcome to the WBA2SS16KruschReinhardtKlein wiki!

## Gliederung:

1. Problem-Szenario und Konzeption

2. Spezifikation REST Webservice

3. Use Cases

### 1. Problemszenario:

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

### 2. Spezifikation REST Webservice
| | Ressource | Methode | Semantik | content-type (req) | content-type (res) |
| --- | --- | --- | --- | --- | --- |
| x | /Rezepte/{:id} | GET | liefert das gesamte Rezept | application/json | application/json |
| x |  /Rezepte/{:id} | PUT | Rezept aktualisieren, bearbeiten | application/json | application/json |
| x |  /Rezepte/{:id} | DELETE | Rezept löschen | application/json | application/json |
| o | /Rezepte/{:id}/Zutaten | GET | liefert Zutaten | application/json | application/json |
| x | /Rezepte | GET | listet alle Rezepte auf | application/json | application/json |
| x | /Rezepte | POST | neues Rezept anlegen | application/json | application/json |

Zutaten als Array, Zutat 300 Gramm, atomare Einheiten nicht "300 Gramm" 
Bilder im Rezept einfügen

/* ------- */

| | Ressource | Methode | Semantik | content-type (req) | content-type (res)  Status |
| --- | --- | --- | --- | --- | --- |
| x | /Wg/{:id} | GET | gibt eine WG (id, name, strasse)zurück | application/json | application/json |
| x | /Wg/{:id} | POST | erzeugt eine WG | application/json | application/json |
| x | /Wg/{:id} | DELETE | löscht eine WG | application/json | application/json |
| o | /Wg/{:id}/Einkaufsliste | GET | gibt die Einkaufslisten der WG wieder | application/json | application/json |
| x | /Wg/{:id}/Einkaufsliste/{:id} | GET | gibt eine Einkaufsliste aus | application/json | application/json |
| x | /Wg/{:id}/Einkaufsliste/{:id} | POST| erstellt eine Einkaufsliste | application/json | application/json |
| x | /Wg/{:id}/Einkaufsliste/{:id} | DELETE | löscht eine Einkaufsliste aus | application/json | application/json |
| o | /Wg/{:id}/Einkaufsliste/{:id} | PUT | bearbeitet eine Einkaufsliste | application/json | application/json |

Eine Einkaufsliste hat eine ID und einen Namen wie z.B. Geburtstagsliste, Abendessen...

/* ------- */

| | Ressource | Methode | Semantik | content-type (req) | content-type (res)  Status |
| --- | --- | --- | --- | --- | --- |
| X | /Zutat/ | GET | listet alle Zutaten auf | application/json | application/json |
| X | /Zutat/{:id} | GET | gibt eine Zutat zurück | application/json | application/json |
| X | /Zutat/{:id} | PUT | ändert eine Zutat | application/json | application/json |
| X | /Zutat/{:id} | POST | fügt eine Zutat hinzu | application/json | application/json |
| X | /Zutat/{:id} | DELETE | löscht eine Zutat | application/json | application/json |

### 3. Use Cases:
**1.Szenario**: Ein Nutzer hat am nächsten Tag Geburtstag und möchte für seine Grillparty einkaufen gehen. Er geht zum nächsten Rewe und besorgt alle Lebensmittel. Nachdem Bezahlen löscht er diese Einkaufsliste.

x legt neue Einkaufsliste an

x füllt die Einkaufsliste

x löscht die Einkaufsliste

**2.Szenario**: Ein Nutzer hat bei einer anderen WG mitgegessen. Er sucht das Rezept um es nach zu kochen und fügt die Einkaufsliste seiner WG zu, damit alle Lebensmittel dafür eingekauft werden.

x sucht Rezept

x greift auf das Rezept und Zutaten zu

x legt neue Einkaufsliste an

x trägt Lebensmittel in Einkaufsliste ein

**3.Szenario** Eine WG hört von diesem Dienst und beschließt ihn auszuprobieren. Sie erstellen eine neue WG-Gruppe und suchen sich ihre ersten Gerichte aus, die sie nachkochen wollen.

x erstellen eine neue WG

x suchen Rezepte

x greifen auf ein bestimmtes Rezept zu

x legen neue Einkaufsliste an

x fügen Zutaten hinzu 