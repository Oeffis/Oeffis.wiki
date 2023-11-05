<h2 align="center">Route Planner</h2>

<img align="left" src="https://github.com/Oeffis/Oeffis/assets/65868918/9381208e-f225-4b4c-b320-20737ef5518b">

The **Route Planner** represents the startpage of Öffis. On the topside of the startpage the **banner** is displayed which consists of the [burger menu](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Favorites#burger-menu) and the app logo. Underneath the banner the Route Planner is located. 

There is a **map** which at least displayes the current location of the user. Underneath of it the Route Planner Component appears which has a **date-time component**. The user can adjust the date and time of arrival or departure. By default it contains the current time and date. The user can also switch back to the current time with tapping on the button "jetzt".

Furthermore there are two **input fields** located to enter the starting and ending point of the route. There is the posibility to swap both locations at any time by tapping on the button on the right. By tapping on one of the two input fields a [modal](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#modal) opens. As soon as there is an input in the input field the user can delete it with the "x" on the right side. Besides that the location entered will be displayed on the **map** as pin. 

After entering both locations their pins will be connected through a straight, interrupted line. The icon inside of the pins matches the type of the selected location. Only after selecting a starting and ending point there is the possibility to **add** this route **to favorites**. Otherwise the button will be disabled. If this route already is a favorite the heart button is filled and by tapping the route will be removed from favorites. By tapping the button with the lens right next to it the user starts the **search** for suitable routes and [available routes](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#available-routes) will be displayed. This button is also disabled until both starting and ending point are entered. 

<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>

<h2 align="center" >Modal</h2> 

<img align="right" src="https://github.com/Oeffis/Oeffis/assets/65868918/e2f5e4a3-215e-445f-84d0-89ed5cfe081f">

After tapping on the **input field** for starting or destination point the **modal** opens which also overlays the banner. With tapping on "Abbrechen" or the back button on the phone the modal will be closed and the user is navigated back to the [route planner](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#route-planner). The **selection list** appears while typing in the input field and it contains possible locations and concrete stations. This results have their assigned icon / image which is the same as inside the pin for the map. Without typing the list contains all favorite locations. 

It is possible to select a location as **favorite** or delete from favorites with tapping on the heart button. Also the results can be displayed on the **map** for better georaphical localization. To get to the map view the user needs to tap on the floating button which switches in the map view to a button for getting back to the selection list. The input can be altered or deleted in the map view as well. By selecting a location form the map or the selection list the user will be nagivated back to the [route planner](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#route-planner) and the location will be added in the according input field.

<p>&nbsp;</p>
<p>&nbsp;</p>

<h2 align="center">Available Routes</h2>

<img align="left" src="https://github.com/Oeffis/Oeffis/assets/65868918/05e7a8c3-5dfe-4385-9b13-54d2ddaafc20">

The possible routes appear by tapping on the search button and are displayed as **list** containing possible routes from start to destination. Each route is displayed in its own component which includes information aboute this route. It includes the departure and arrival time as well as the total duration of getting from start to destination for this specific route. Below that there are the names of used vehicles displayed. But it only shows up to three vehicles. With more vehicles the representation changes to the short form which contains the first and the last vehicle with dots in between. 

The first route is preselected because the user can swipe from right to left to see route details of the [selected route](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#selected-route). The radio buttons on the top side of the page symbolize which of the two pages is open to help user navigate between available routes and route details. The route details for the [selected route](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#selected-route) also opens by selecting another option in the list of available routes. To get back to the [route planner](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#route-planner) the user has to tap on the button at the bottom of the page. The route planner should still contains the current input for easier adjustments at route planning.   

<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>

<h2 align="center">Selected Route</h2>

<img align="right" src="https://github.com/Oeffis/Oeffis/assets/65868918/482e80f1-93ca-4b5c-8afc-3e527f9ca713">

Is a route selected the **map** displays the current location as well as the start and destination of the selected route which are connected with a straight line. The map is foldable. Below it the user gets a detailed representation of his selected route.

In the **details** the route is displayed with every stop and vehicle. Every location is displayed as filled circle and every vehicle with its specific icon / image. It begins with the starting point and continues chronologically. If there is a number of a plattform for departure it is displayed on the ride side of the locations name. Every vehicle representation contains its name, final destination and travel duration. All locations between start and destination have also a total and required transition time. For the destination there is no plattform for departure so the plattform of arrival is displayed. Information on departure and arrival time is available on the left side.

With the radio buttons it is possible to return to the list of [available routes](https://github.com/Oeffis/Oeffis/wiki/Wireframes-for-Route-Planning#available-routes) via swiping. The previously selected route in the list should still be highlighted. By tapping on the play-button on the right side the live navigation will be started. To add or remove this specific route to/from **favorites** the user can tap on the floating heart button.  