[![Build Status](https://travis-ci.org/mobileappdevhm/dev-team-1-cie-app-in-flutter.svg?branch=master)](https://travis-ci.org/mobileappdevhm/dev-team-1-cie-app-in-flutter)

# CIE - Team 01

# Map tab
Using the googleMaps API, a tab on the map can launch Google Maps and give directions to the campus. 

### Dependencies:
`location: "^1.2.0"`  
`url_launcher: "^3.0.1"`  

### Other adjustments
* In ios/Runner: Addition to `info.plist` file:
    ```xml
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>The app would like to use your location</string>
    <array>
    	<string>googlechromes</string>
    	<string>comgooglemaps</string>
	</array>
    ```

* In android/src/main: Addition to `AndroidManifest.xml` file:
    ```xml
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    ```

### What it does:
* Show a map of the three Hochschule Muenchen campuses
* Show your current location in the map and giving you directions to the campus. 

### Next steps:
* Display preferred Maps first

### Screenshot
1. Default Screen
![Defualt Screen1](Images/Page/Map/map1.png)
![Defualt Screen2]((Images/Page/Map/map2.png))
![Defualt Screen3]((Images/Page/Map/map3.png))

2. Google Map

![Google Map]((Images/Page/Map/map4.png))

### Conclusion
- UI was improved
	- Map view was stretch for better view.

The tutorial I used to code the first basic working example can be found [here](https://ericwindmill.com/zero-to-one-with-flutter-google-maps-app-pt-1/)

[home](https://github.com/mobileappdevhm/dev-team-1-cie-app-in-flutter/wiki)