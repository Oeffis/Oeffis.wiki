<h2 align="center">Startseite</h2>

<img align="left" src="https://github.com/Oeffis/Oeffis/assets/65868918/b5cd7c5e-6478-486e-aba6-4df49889bcec">


Der Routen Planer ist die Startseite der Öffis App. Oben im Banner befindet sich das Burger Menu und das App Logo. Darunter beginnt der eigentliche Routenplaner. 

Es gibt eine Map die zu jeder Zeit mindestens den aktuellen Standort anzeigt. Darunter befindet sich die Route Planner Component. Dieser enthält die Möglichkeit ein Datum und eine Uhrzeit auszuwählen. Standardmäßig wird die aktuelle Zeit eingestellt. 

Des Weiteren befinden sich dort zwei Eingabefelder für den Start- und den Zielort. Als Startort kann der aktuelle Standort des Benutzers gewählt werden. Zu jeder Zeit können die beiden Orte mit Hilfe des Buttons auf der rechten Seite getauscht werden. Beim Tippen auf eine der beiden Schaltflächen öffnet sich ein [Modal](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#modal). 

Nach Eingabe der Orte werden beide als Pins auf der Karte dargestellt und mit einer geraden Linie verbunden. Das Bild innerhalb des Pins passt sich an den Typen des Ortes an. Erst nach Auswahl von Star- und Zielpunkt ist es möglich die Route zu den Favoriten hinzuzufügen. Ist sie bereits als Favorit vorgemerkt wird das Herz ausgefüllt und kann durch erneutes Tippen wieder aus den Favoriten entfernt werden. Mit dem Button rechts daneben wird die Suche nach geeigneten Routen gestartet und [verfügbare Routen](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#available-routes) angezeigt. Auch das ist er nach Eingabe von Start- und Zielort verfügbar. 

TODO: Auf Englisch umschreiben
TODO: Im Text aufnehmen, dass die Kreuze nur zum Löschen der Eingabe sind und sie nicht angezeigt werden, wenn das Textfeld leer ist.

<p>&nbsp;</p>
<p>&nbsp;</p>

<h2 align="center" >Modal</h2> 

<img align="right" src="https://github.com/Oeffis/Oeffis/assets/65868918/a9e6d587-278e-4faf-99b3-79022b780be3">

Nachdem im Routenplaner auf das Eingabefeld für den Start- oder Zielort getippt wurde öffnet sich das Modal. Es legt sich über die gesamte Anwendung und überdeckt so auch den Banner. Mit einem Tippen auf das Kreuz oder auf Zurück soll das Modal verlassen werden und der Benutzer zurück zum Routenplaner kommen. Beim Eintippen eines Ortes erscheint eine Auswahlliste mit möglichen Orten und konkreten Haltestellen. Diese erhalten das ihnen zugeordnete Icon / Image, das auch als Pin festgelegt ist. Es gibt die Möglichkeit innerhalb der Auswahlliste einen Ort per Tippen als Favoriten zu markieren oder als Favorit zu löschen. Des Weiteren können sich (wie viele?) die Orte auf der Karte angezeigt werden um sie geografisch besser einordnen zu können. Mit der Auswahl eines Ortes in der Auswahlliste oder auf der Karte kommt der Benutzer wieder zurück zum Routenplaner und der ausgewählte Ort wird in das entsprechende Feld eingetragen. 

TODO: Herausfinden wie viele Orte auf der Karte maximal angezeigt werden.
TODO: Wie wird die Map nun endgültig aufgerufen? --> Floating Button
TODO: aus dem Bild die Icons entfernen
TODO: Wie kommt man von der Karte wieder zurück zum Modal? --> Floating Button

<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>

<h2 align="center">Available Routes</h2>

<img align="left" src="https://github.com/Oeffis/Oeffis/assets/65868918/518cbabc-ee2c-4ee2-9033-c5a182120298">

Die Verfügbaren Routen erscheinen wenn der Button zur Suche nach Routen gedrückt wurde. Es erscheint eine Liste, die alle möglichen Verbindungen vom angegebenen Start zum Ziel enthält. Angegeben wird die Uhrzeit mit der die Route startet und die erwartete Ankunftszeit. Daneben befindet sich die Dauer der gesamten Route in Minuten. Des Weiteren befindet sich dort auch eine Kurzansicht der verwendeten Verkehrsmittel. Um zurück zum Routenplaner zu gelangen befindet sich ein weiterer Abschnitt unter dem Banner, der einen Button enthält. Die Kreise symbolisieren, dass sich der Benutzer auf der ersten von zwei Seiten befindet. Mit einem Tippen auf den zweiten Kreis oder mit dem Wischen von rechts nach links auf einer der Routen gelangt der Benutzer zur zweiten Seite, die die [Selected Route](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#selected-route) im Detail darstellt. Bei einem Tippen auf eine Route bekommt der Benutzer zur [Selected Route](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#selected-route) eine Kartendarstellung. 

TODO: Soll die Dauer in Minuten angegeben werden oder in Stunden und Minuten? Stunden und Minuten wären besser. --> Stunden & Minuten
TODO: Sollen alle Verkehrsmittel aufgelistet werden? --> Ja
TODO: 3 Fashrzeuge werden noch angezeigt, ab 4 nur noch erstes, ..., zweites

<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>

<h2 align="center">Selected Route</h2>

<img align="right" src="https://github.com/Oeffis/Oeffis/assets/65868918/9241b11f-155f-4e1b-9f38-ac52f3084195">

Wird eine Route per Tippen ausgewählt öffnet sich eine Karte mit dem aktuellen Standort sowie dem Start- und Zielpunkt der aktuellen Route, die durch eine Linie miteinander verbunden sind. Mit dem Wischen nach rechts auf der ausgewählten Route werden die Routendetails geöffnet und die Karte minimiert. Die Ansicht aus der Liste wird um einen detaillierten Routenablauf ergänzt. Zu sehen ist der Startpunkt sowie die Uhrzeit zu der die Route beginnt bzw. das erste Verkehrsmittel abfährt und ggf. das dazugehörige Gleis. Stationen und Orte werden außerdem durch einen Kreis dargestellt. Zwischen ihnen wird immer das verwendete Verkehrsmittel angezeigt, das durch ein Icon / Image dargestellt wird. Zusätzlich gibt es die Informationen zur Bezeichnung des Verkehrsmittels und der Endstation, sowie die Zeit der Abfahrt, der Ankunft und der gesamten Fahrzeit mit diesem Verkehrsmittel. Über der ausgewählten Route befindet sich wieder eine Navigation. Mit dem Button links gelangt der Benutzer zurück zum Routenplaner. Über den Button rechts wird die Live Navigation gestartet. Ganz unten im Bildschirm befindet sich die Möglichkeit diese spezielle Route mit Zeiten unter Favoriten zu speichern oder aus den Favoriten zu löschen. 

TODO: Welche Routendetails werden angezeigt, wenn keine Route ausgewählt wurde, aber das Fester über den runden Button geöffnet wird? Die erste Route?
Ist keine Route ausgewählt werden die Radio Buttons nicht angezeigt, erst wenn etwas ausgewählt wurde
Swipen führt dazu, dass die bereits ausgewählte Route in Detailansicht angezeigt wird. Oder beim Klick auf den Radio Button oder beim erneuten Klick auf das selcted Item.
TODO: Wireframe aktualisieren, Linien in der Detailansicht durchgehend.
TODO: Warum haben wir Abfahrt doppelt? --> geklärt