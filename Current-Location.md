## ** Code to display the Current Location**
To develop a code for android app to display current location using Android Studio. Below is Manifest code to include the access permission to the location using the below code.

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/ICP5/documentation/androidmanifestXML.PNG)

In order to We need to connect to google maps api we need a key which is included in String inside Resources. Which will be reflected in android manifest by which we will be able to enable google maps in our app.
 
![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/ICP5/documentation/google_maps_api_xml.PNG)

In the below java code there is onMapReady() function in which we get the location from Network provider using getlastknownlocation(LocationManager.NETWORK_PROVIDER) and we get latitude and longitude using getLongitude() and getLatitude(). To display these we use addMarker(). Before displaying location if the user has not enabled the location permission for the app then we populate a message saying enable the location.

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/ICP5/documentation/java%20code.PNG)

### **Output**

Enabling the location of the app.

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/ICP5/documentation/location%20access.png)

Output displaying the current location with latitude and longitude.

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/ICP5/documentation/output.png)