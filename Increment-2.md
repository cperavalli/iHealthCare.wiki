# iHealthCare

### Objective:

The core idea is to build an intelligent and adaptive symptom checker and to provide the patient with the potential diagnoses and recommend doctor accordingly. Scheduling an appointment with the doctor, if required.
To create a unique platform where the application asks patient, possible set of questions on symptoms based on his previous responses and diagnose intelligently.
Provides patient with the possible health conditions along with severity and description of the same.
It also helps the patient to schedule an appointment with the nearest doctor on the list for medical condition.

### Specific features 

###Diagnose: 
This feature makes the patient to interact with a set of possible questions on the symptoms based on the responses given by the user previously. 
###Appointment Scheduling: 
This feature helps the patient to schedule an appointment with the nearest doctor on the list for the medical condition, based on the reviews from customers
###Monitoring Health Condition: 
This helps the user to monitor his/her health condition based on the previous diagnosis. 
###Nearby Doctors: 
This feature gives the patient with the nearby doctors list and it will even show the path to the location of doctors within a specified distance. 2.4 Significance This app

### Click on the <a href="https://www.fluidui.com/editor/live/livePreview/cF8yRHFVT1hUYVp3ZlJpbWV1RWNtczRsMWZkbTJlSzU1UA==">link</a> to experience UI. Feel free to click on buttons. :)

## Design Diagrams

### Architecture Diagram

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%201/Architecture.JPG)

### Use Case Diagram

![Use case](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%201/useCaseDiagram.JPG)

## Wire Frames

### Project Flow

![Project flow](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%201/project_flow_inc_1.JPG)

### Increment - 2 - <a href="https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/Increment%202.pdf">Plan and Project Report</a> 

For the second increment, we are modifying the user interface and implementing Google Authentication, Facebook Authentication,implementing Signup screens which fetch user details,displaying diagnosis questions.Apart from these, we updated the Class diagram and created test cases and integrating all the modules.

### Existing Services/REST API

The below mentioned API’s are used in the second increment to make it a user-friendly application.
1.Facebook Authentication API:
As Facebook is a social platform where many people are connected, the Facebook Authentication API will let users to create an account easily with their Facebook account.
2.Google Authentication API:
In similar to that of Facebook, many users are connected to Google so by making Google Authentication to the users of our will make them easy to sign up to our application.

API’s to be Implemented:
•	Infermedica
•	Better Doctor API
•	Google Maps API




### Introduction Screen

Below are the screen shots of the Introduction Page where Login and Sign up buttons are present. Apart from that the images present in this screen scrolls automatically which represent the facilities we are providing like diagnosis, doctors appointment and nearby doctors.

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/Autoslide.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/autoslide2.png)

### Login Screen

In the login screen, we give the username and password to login and apart from that we can also login through Facebook and Google. On clicking on Facebook button, we are navigated to the Facebook login window and it is similar for Google too.

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/login.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/fb%20oAuth2.jpeg)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/Fb%20oauth.jpeg)

### Sign Up Screen

In the Signup screen, we take the basic details of the user. We created four fragments for various details with one activity. The basic details like gender, age, height and weight are taken so that it can be used for the patient’s diagnosis.

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/signup1.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/Signup2.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/Gender.jpeg)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/personal%20details.jpeg)

### Home Screen

The user can start the diagnosis here by responding to some questions that are posted in this screen and depending on the user’s response to the previous question the next question will be posted. There are different types of question models like single type,multiple type. The Next button appears after the user answers the question. 

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/basic%20symptom%20info.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/q1.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/btn%20enabled%20for%20q1.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/q2.png)

![](https://github.com/Chaitanyaperavali/iHealthCare/blob/master/documents/Increment%202/q3.png)




