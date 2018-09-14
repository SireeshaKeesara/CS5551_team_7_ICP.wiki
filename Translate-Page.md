## **Login Activity**

A Login Page for translating entered text in English to other languages like Russian, Indian many more. It consists of XML code for layout where I have used  two EditText entry widget which enables the user to give their credentials to get access to the application and also there a Button entry which onclick has to do some authentication of the entered credentials. Below is the XML code for Login Page.

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/login%20xml.PNG)

### **Page Layout**
![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/Screenshot_2018-09-14-00-27-07-934_tutorial.cs5551.com.translateapp.png)


Once a User enters login details and clicks on Sign in button it directs to a method call which is a java code authentication for the entered details. In the Java Code we use two methods one is method call from Button entry and other is onCreate(Bundle savedInstanceState) which is used to save the instance state. If the entered details are correct then it directs to the Translate Page. Or if the entered details are not correct then it throws an Error Message.

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/login%20java.PNG)

### **Page Layout**
![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/Screenshot_2018-09-14-11-59-57-393_tutorial.cs5551.com.translateapp.png)

**Error Message**
![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/Screenshot_2018-09-14-12-41-28-048_tutorial.cs5551.com.translateapp.png)

## **Translate Activity**

A Translate Page to enter any text in English and select a language from drop down list to translate. In XML code Spinner tag is used which helps in generating a list of drop down language by taking entries from the Strings XML under Values tab. User will be able to select a language from list. A Button 

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/translate%20xml.PNG)

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/strings%20xml.PNG)

After Selecting a language to translate user clicks on Button entry which onclick has to convert the text from English to the selected language by using the java logic below. Whenever we do a click on convert it calls translate method which sends a request to the Translate Yandex ApI using a Key and appropriate URL if the request is successful we get a response from API and we store the response in JsonObject and print the response.
![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/translate%20java.PNG)

### **Translate Layout**
![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/Screenshot_2018-09-14-00-25-55-204_tutorial.cs5551.com.translateapp.png)

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/Screenshot_2018-09-14-00-26-27-256_tutorial.cs5551.com.translateapp.png)

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/Screenshot_2018-09-14-00-26-40-254_tutorial.cs5551.com.translateapp.png)

![](https://github.com/SireeshaKeesara/CS5551_team_7_ICP/blob/master/Screenshot_2018-09-14-00-26-56-969_tutorial.cs5551.com.translateapp.png)


Q1 -Differences between Linear, Framed, Relative & Constrained layouts

**Frame Layout**: This is designed to block out an area on the screen to display a single item.
**Linear Layout:** A layout that arranges its children in a single column or a single row.
**Relative Layout:** This layout is a view group that displays child views in relative positions.
**Table Layout:** A layout that arranges its children into rows and columns.

Q2- Implicit and Explicit Intent

**Implicit Intents** are used when you have an idea of what you want to do, but you do not know which component should be launched. Or if you want to give the user an option to choose between a list of components to use. If these Intents are send to the Android system it searches for all components which are registered for the specific action and the data type. If only one component is found, Android starts the component directly.
**Explicit Intents** are used to call a specific component. It tells the Android OS to Start the second activity immediately after completing the current activity.

Q3- Do the android apps have main()

In case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.


