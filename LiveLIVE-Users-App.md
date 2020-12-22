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

We are using [Room](https://developer.android.com/jetpack/androidx/releases/room) for our on-device database.
- In the below document "database" and "on-device database" are used interchangeably.
### `Short description for Room`
- It is a layer over [SQLite](https://developer.android.com/training/data-storage/sqlite) database, Room help for use SQLite with less boilerplate.
- Room helps us to create a small(but great functionalities) on-device database.
- We can perform CRUD operations on the database using the room.

## Using Room
1. To use Database we need to create a table, using Room we can do that using a class(called as **"Entity"**) with attributes(variables ) are as a column and datatype of variables as a column datatype.
 - This app is about storing Orders which are favorite to the user, hence we are storing Order with user id and channel-id and user-id combinedly is a composite key.
 ### Entity Class
```
@Entity(primaryKeys = {"user_id","channelId"})
public class Streams {

    @NonNull
    String _id;

    @NonNull
    String user_id;

    @NonNull
    String channelId;

    @NonNull
    String channelName;
}
```
2. Second we need a **DAO**(data access object) class. It will be used for querying the database. In this class, we need to write every possible query that we need to run the app. (Every Insert, Update, and Delete queries).
 - We need 4 queries for this app. 
  1. Insert an Stream.
  2. Delete an Stream.
  3. Every Stream for a Specific user (we have used **LiveData** for that)
  4. Find a Specific Stream for User (to check if a specific stream is there for a specific user)
 ### DAO class
```
@Dao
public interface StreamsDAO {

    @Insert
    void insert(Streams streams);

    @Delete
    int delete(Streams deleteStream);

    @Query("Select * from `Streams` where user_id=:user_id and channelId=:channel_id")
    Streams findStreamWhereIdAndUserId(String user_id, String channel_id);

    @Query("Select * from `Streams` where user_id=:user_id")
    LiveData<List<Streams>> FindAllStreamsForUser(String user_id);

}
```

3. Third we need Database Class, which will provide you database instance on which we can query(using DAO). It is best practice to have one instance of Database in use for the whole app.
 - As suggested before there should be only one Database instance for the whole app, we are returning the same instance if it is present in the app.
  ### Database Constructor
```
    static RoomDataBase getDatabase(final Context ctx){
        if (instance == null){
            synchronized (RoomDataBase.class){
                if (instance == null){
                    instance = Room.databaseBuilder(ctx.getApplicationContext(), RoomDataBase.class,"room_database")
                            // wipes and rebuilds instead of migrating
                            // if no migration object
                            .fallbackToDestructiveMigration()
                            .addCallback(roomCallback)
                            .build();
                }
            }
        }
        return instance;
    }

```
## `Note: every query should not be performed on UI Thread`
## Use of ViewModel
This app also uses [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel), a class used for storing Data for Activity, and Activity can get Data back if gets destroyed for some reasons(like the rotation of device).<br>
For this app ViewModel Class is used As Mediator(as suggested by documentation) between Room and Activities and Fragments.

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/User_Fav_Stream_List.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the favorite streams list page to which the users are authorized to view.

### `Implementation`

> * User will be able to see the list of favorite streams that the user is authorized to view.
> * User has the option to un-favorite the streams and the list will be deleted from the Favorite Streams.

### `Data Design`
- All things about the room are explained above.

3. ## **Stream Viewing Page**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/User_Downstream.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the viewing page where the user can downstream the channels.

### `Implementation`

For viewing a channel, App needs to create a remote media Object of RemoteMedia Class.
- Remote media object will prepare for getting remote video and audio data.
- Remote media will prepare a decoder for decoding audio and video.
- Remote media will prepare the output device (you can also say sink).
To use the Remote media we need a Connection to the channel.
- To create a connection to the channel App uses the "Helper" object, which under the hood it uses [LiveSwitch SDK](https://help.frozenmountain.com/docs/liveswitch/clients/android)
- Helper object will only get the audio and video feed from the channel.
- Helper object will use RemoteMedia object and perform getting remote media and setting up the output device.
- Using remote media Helpwe object will get the video feed and show it on screen.

### `Data Design`

There are many asynchronous tasks which can be briefly named as:
- registering the user
- joining the channel
- getting a connection
- getting output media devices
- getting the media feeds.

As these tasks depend upon each other we need an interface to manage the function calls.
For that, we created an interface in Helper Class and implemented it on Activity.
As soon as a task is over it will call a function in Activity and which can then start the next task.

