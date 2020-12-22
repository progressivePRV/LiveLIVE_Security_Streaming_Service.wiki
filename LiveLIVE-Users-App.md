# **LiveLIVE Users App**

1. ## **Login Screen**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/User_Login.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the login page where the user can login to his or her channels for downstreaming.

#### Two Factor authentication

As this app is developed on the basis of security purpose the users should go through two factor authentication as described below.

### `Username and Password`

The user will have to enter the user name and password in this screen. If the user name and password is correct then the user will be allowed to enter the face authentication screen. The user will be given a token for validating the face which will have an expiry of 5 mins. 

### `Face Authentication`

The user should capture the face as shown in the image below and press ok for verifying the screen. Once the face is verified then the user is allowed to see the channels that the user is authorized to see.

<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/User_face_authentication.jpeg" width="200" height="395"><br>

### `Implementation`

> * User can login from this screen by clicking on the Login Button.
> * Appropriate validations have been added for user email and password.
> * The user has to provide his face for face verification authentication.
> * If the face is not authorized appropriate validation messages are thrown

### `Data Design`
- The login credentials are stored in the Mongo database where the user details are maintained. To know more about this please visit the Node JS wiki in the same repo.
- As mentioned before once the user logs in the face should be verified in next 5 mins. Or else the token will be expired and the user has to login again.
- The faces are uploaded in the firebase storage. They are named in the following format. Image_<UserID>_original and Image_<UserID>_copy. The original image are stored in the storage by the admin when the user is created. The copy image is stored in the storage when the user clicks a picture for face verification and once the face is verified then the image is deleted from the storage. The below screenshot displays how the firebase storage with the image list looks like.

<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/User_Firebase.png" width="800" height="395"><be>

- The users verification token is present in the shared preference of the application. When the user opens the app, the app first checks if a token is present in the shared preference. If a token is present the app will be checking if the user is still authorized and based on the response the user will be moved to the channel list screen or a toast message saying the token has expired will be displayed. 

2. ## **Streams List**

### All Streams List

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/User_All_Stream_List.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the streams list page to which the users are authorized to view. A search by channel name is present for searching the channels.

### `Implementation`

> * User will be able to see the list of streams that the user is authorized to view.
> * User has the option to search for the streams by entering the channel name in the search field.
> * User has the option to click on the cross button to reset the search
> * User has the option to favorite the streams and the list will be displayed in the Favorite Streams page which is explained in the next section.

### `Data Design`
- A recycler view is implemented that displays the list of channels.
- When the user enters the search and clicks on the search button, the appropriate API is called which fetches the list of channels.
- When the user clicks on the Favorite button in the view then the channel will be added to the favorite list which is maintained in the Rooms as explained in the next section.
- The favorites can be deselected which will remove the channels from the favorites.
- A screenshot displaying the search results are as shown below.

<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/User_Search_Stream_List.jpeg" width="200" height="395"><be>

### Favorite Streams

Before we begin to explain about this screen we would like to give a short introduction about Rooms.
