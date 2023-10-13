<h2 align="center">Startseite</h2>

<img align="left" src="https://github.com/Oeffis/Oeffis/assets/65868918/b5cd7c5e-6478-486e-aba6-4df49889bcec">

The Route Planner represents the startpage of Öffis. On the topside of the startpage the banner is displayed and it consists of the burger menu and the app logo. Underneath the banner the Route Planner is located. 

There is a map which at least displayes the current location of the user. Underneath of it the Route Planner Component appears which has a date-time component to adjust the date and time of (arrival and) departure. By default it contains the current time and date. 

Furthermore there are two input fields located to enter the starting and ending point of the route. There is the posibility to swap both locations at any time by tapping on the button on the right. By tapping on one of the two input fields a [modal](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#modal) opens. As soon as there is an input in the input field the user can delete it with the cross on the right side. Besides that the location entered will be displayed on the map as pin. 

After entering both locations their pins will be connected through a straight, interrupted line. The icon inside of the pins matches the type of the selected location. Only after selecting a starting and ending point there is the possibility to add this route to favorites. If this route already is a favorite the heart button is filled and by tapping the route will be removed from favorites. By tapping the button with the lens right next to it the user starts the search for suitable routes and [available routes](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#available-routes) will be displayed. This is also locked until both starting and ending point are entered. 

<p>&nbsp;</p>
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