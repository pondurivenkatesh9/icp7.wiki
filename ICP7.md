## Firebase Authentiction application using Ionic

***

TEAM : 9-2

VENKATESH PONDURI

CLASS ID : 29

GITHUB : https://github.com/pondurivenkatesh9/icp7

SUSHMANTH MAKKENA

CLASS ID : 18

WIKI LINK : https://github.com/sushmanthmakkena/icP-7/wiki/icP-7

***

The aim of this tutorial is to create an ionic application. The Application has plugins like firebase Authentication and camera. When user gets registered with the application the details of the user are stored in firebase account. After registration the user gets login the application and he/she was directed the main activity of the page where the user can find the camera symbol. By taking the picture the image is stored in the fire base database.

After coding the application run the ionic serve in command prompt after changing the directory to application path.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/01%20ionic%20serve.png)

After running ionic serve in command prompt then the user is directed to registration page. The user should register the application with user name and password.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/02%20registering%20the%20application.png)

After the completion of the registration process the details of the user are stored the fire base authentication as shown below. 

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/03%20firebase%20data%20of%20registration.png)

Now the user gets logged in after providing the registered email address and paswword.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/04%20Login%20in%20browser.png)

To run the application in android run the command " ionic cordova run android in command prompt " Then the app is deployed in the system. Copy the deployed app to mobile and install it. Login the application with registered mail address and password. 

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/05%20ionic%20run%20android.png)

After providing the email address and password user login the application. 

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/06%20login%20in%20mobile.jpg)

If login is successful then the user is directed to the main activity page where there is a camera application.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/07%20login%20success%20in%20mobile.jpg)

On clicking on the camera icon the user directed to camera plugin and able to take picture. After taking the picture the user is asked to upload the picture. On clocking on upload the image is uploaded to database.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/08%20IMAGE%20UPLOADED.jpg)

uploaded image is also shown in application and the same image will be stored in the fire base database.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/09%20image%20taken%20in%20mobile.jpg)

when we refresh the web page where the user account is logged in then we can see the image we  have taken in mobile.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/10%20Uploaded%20image%20in%20browser.png)

The below image shows the images stored in different accounts in database of firebase account.

![](https://github.com/pondurivenkatesh9/icp7/blob/master/documentation/11%20saved%20image%20in%20firebase.png)

REFERENCES:

https://umkc.app.box.com/s/1bygxq6tqsbdhcin471gx8rf9bfkcl9l

https://umkc.app.box.com/s/mwu4c8u76x2oh811x40dtho4n8y9dll9

https://console.firebase.google.com/