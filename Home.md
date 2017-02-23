**Objective**
The main aim of this tutorial is to develop a android application that contains Signup page with basic details such as First name, Last name, Image, Address etc.Image should be populated by using Camera or Gallery.Address should be populated using Location Manager. After Signup the home page should have a Map with Custom Marker i.e image from Signup form at current location.

**Software/API used**

Google Maps API, Android Studio.


In the Login page the user can Login by giving Email-id and Password.

![](https://github.com/sindhumudireddy16/Labassignment5/blob/master/documents/login1.PNG)

If the user doesn't have account then he has to click on 'Signup' link, which will be redirected to Signup page. In the Signup page the user can upload image from Camera/Library and he has to enter all the details such as Name,Email,Password,Address. If the user clicks on capture image icon then the options Take Photo/Choose from Library options will be given to user.

![](https://github.com/sindhumudireddy16/Labassignment5/blob/master/documents/signup1.PNG)

Once the image is captured it will be displayed in Sign Up page as shown below.

![](https://github.com/sindhumudireddy16/Labassignment5/blob/master/documents/signup3.PNG)

Once Image is selected either by using Camera/Gallery, then all the details such as Name,Email,Password and Address has to be entered before clicking on 'Sign Up'. The Address field is either auto-filled (if GPS is on) or any manual address can be selected. Once Sign Up button is clicked then it will be redirected to Home page that contain Google Map with Marked location as the Address selected in Signup page. Also at the marker the image that is selected during registration will be displayed as shown below. Location Manager is used to display the selected address on Google Maps based on Latitude and Longitude of the Address.

The below are the two screenshots of Map Location for image selected from Gallery(These are the images when my android device is connected).

![](https://github.com/sindhumudireddy16/Labassignment5/blob/master/documents/Screenshot_2017-02-23-07-16-08-720_com.example.sindhu.mapsconfirm.png)


![](https://github.com/sindhumudireddy16/Labassignment5/blob/master/documents/Screenshot_2017-02-23-07-16-30-117_com.example.sindhu.mapsconfirm.png)