## Use Cases

### Use Case 1: Rezepte anzeigen lassen<br>
Actor: Benutzer<br>
trigger: Möchte ein Rezept angezeigt bekommen<br>
precon: Rezepte wurden hinzugefügt<br>
main flow: <br><br>
1. Benutzer klickt auf den Punkt "Rezepte durchstoebern"<br>
2. Benutzer klickt auf das gewünschte Rezept<br>
3. Benutzer sieht sich das Rezept an<br><br>
Postcon: Rezept wurde angezeigt<br>
End: Benutzer kehrt mit "Zurück zur Startseite" zur Startseite der Anwendung zurück<br>
<br>
<br>
### Use Cases 2: Rezept löschen<br>
Actor: Benutzer<br>
trigger: Rezept soll gelöscht werden<br>
precon: Rezept ist vorhanden<br>
main flow: <br><br>
1. Benutzer klickt auf den Punkt "Rezepte durchstöbern"<br>
2. Benutzer klickt auf das gewünschte Rezept <br>
3. Benutzer klickt auf Button "delete" um das angewählte Rezept zu löschen<br>
4. Benutzer kommt auf eine Seite, wo er gefragt wird wohin er jetzt möchte.<br><br>
Postcon: Rezept wurde gelöscht<br>
End: Benutzer kehrt auf gewünschte Seite zurück<br>