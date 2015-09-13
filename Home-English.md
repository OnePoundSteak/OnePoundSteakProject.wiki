This Repository is Travel Application made by the Team "OnePoundSteak"
Now this project is prototype, so It plans to update gradually.

****Team Member****


Founder and Leader : **Tomohito Suzaki**

Osaka People : **Yoshiro Yatani**

author : **Arata Honda**

****Source Placement****

"app->src->main"

1. java File (OnePoundSteakProject/app/src/main/java/honda/onepoundsteakproject/)

* **InputMain.java**

Screen that receives the input.
Give your money, time, latitude and longitude, and 
It will transition to the Output screen(Output.java)using Intent

* **OutputMain.java**

Expressed recommendation spot list using optimization method of sightseeing spot
from information of InputMain.java by ListView(Now Button).
When tap the name of sightseeing spot, 
send giving latitude,longitude and sightseeing information to GoogleMap(MapsActivity.java).

* **SpotInf.java**

Class to assign tourist destination place name, latitude, longitude, and the evaluation value

* **OperateSpotInf.java**

It stores the SpotInf class to ArrayList.

* **MapsActivity.java**

Latitude and longitude, and was acquired from OutputMain.java
The delivery to GoogleMap from tourist destinations of latitude and longitude, and starts the navigation plan