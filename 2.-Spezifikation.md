### 2. Spezifikation REST Webservice
| | Ressource | Methode | Semantik | content-type (req) | content-type (res) |
| --- | --- | --- | --- | --- | --- |
| x | /rezepte/{:id} | GET | liefert das gesamte Rezept | application/json | application/json |
| x |  /rezepte/{:id} | PUT | Rezept aktualisieren, bearbeiten | application/json | application/json |
| x |  /rezepte/{:id} | DELETE | Rezept löschen | application/json | application/json |
| x | /rezepte/{:id}/zutatenliste | GET | liefert Zutaten | application/json | application/json |
| x | /rezepte/{:id}/zutatenliste | POST | liefert Zutaten | application/json | application/json |
| x | /rezepte/{:id}/zutatenliste | DELETE| liefert Zutaten | application/json | application/json |
| x | /rezepte | GET | listet alle Rezepte auf | application/json | application/json |
| x | /rezepte | POST | neues Rezept anlegen | application/json | application/json |

Zutaten als Array, Zutat 300 Gramm, atomare Einheiten nicht "300 Gramm" 
Bilder im Rezept einfügen

/* ------- */

| | Ressource | Methode | Semantik | content-type (req) | content-type (res)  Status |
| --- | --- | --- | --- | --- | --- |
| x | /wgs/{:id} | GET | gibt eine WG (id, name, strasse)zurück | application/json | application/json |
| x | /wgs/{:id} | POST | erzeugt eine WG | application/json | application/json |
| x | /wgs/{:id} | DELETE | löscht eine WG | application/json | application/json |
| x | /wgs/{:id}/Einkaufsliste | GET | gibt die Einkaufslisten der WG wieder | application/json | application/json |
| x | /wgs/{:id}/Einkaufsliste/{:id} | GET | gibt eine Einkaufsliste aus | application/json | application/json |
| x | /wgs/{:id}/Einkaufsliste/{:id} | POST| erstellt eine Einkaufsliste | application/json | application/json |
| x | /wgs/{:id}/Einkaufsliste/{:id} | DELETE | löscht eine Einkaufsliste aus | application/json | application/json |
| x | /wgs/{:id}/Einkaufsliste/{:id} | PUT | bearbeitet eine Einkaufsliste | application/json | application/json |

Eine Einkaufsliste hat eine ID und einen Namen wie z.B. Geburtstagsliste, Abendessen...

/* ------- */

| | Ressource | Methode | Semantik | content-type (req) | content-type (res)  Status |
| --- | --- | --- | --- | --- | --- |
| X | /zutaten/ | GET | listet alle Zutaten auf | application/json | application/json |
| X | /zutaten/{:id} | GET | gibt eine Zutat zurück | application/json | application/json |
| X | /zutaten/{:id} | PUT | ändert eine Zutat | application/json | application/json |
| X | /zutaten/{:id} | POST | fügt eine Zutat hinzu | application/json | application/json |
| X | /zutaten/{:id} | DELETE | löscht eine Zutat | application/json | application/json |
