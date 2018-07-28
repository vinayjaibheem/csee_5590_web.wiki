## Created an android application having following features.

**Part 1: Face Tracker API (provided by GMS)**

Created a mobile application where I used machine learning API to detect the face and assign an ID, along with this it detects left eye and right eye in human face and predicts the happiness of the person. I used an existing project which is available on google as open source.

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/WhatsApp%20Image%202018-07-27%20at%2019.44.03.jpeg)

App asks for camera permission. Once the permission is granted by user, the application starts.

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/WhatsApp%20Image%202018-07-27%20at%2020.16.59%20(1).jpeg)

The Face tracker API tracks the face and assigns an ID for the persons face. Along with this it detects left and right eyes. Based on all the detected parameters the API predicts what is the happiness value of a person. The above screenshot is with smile, therefore the happiness value is high.

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/WhatsApp%20Image%202018-07-27%20at%2020.16.59.jpeg)

In the above screenshot, happiness value is less because, there is no smile compared to the previous output. The GMS api loads all the dependencies before the app start. It installs all the dependencies in the background.

**Part 2 & 3: Using Phone’s File storage and sensor**

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot_1531538001.png)

Provided an Activity which uses Camera and Proximity sensor.

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot_1531538004.png)

Using Camera feature the pictures captured will be saved into file storage.

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot_1531538013.png)

By proximity sensor, by shaking the phone, displayed color will be changed.

**Source Code**

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot%20(124).png)

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot%20(125).png)

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot%20(126).png)

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot%20(127).png)

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot%20(128).png)

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot%20(125).png)

![](https://github.com/vinayjaibheem/csee_5590_web/blob/master/Mobile%20Lab2/Documentaion/Screenshot%20(129).png)