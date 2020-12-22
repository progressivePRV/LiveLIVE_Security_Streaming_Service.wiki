# **LiveLIVE Admin App**

`Note: IN below documentation "Stream" and "Channel" are used interchangeably.`

1. ## **Login Screen**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Login.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the login page where the admin can login to create or edit a channel for upstreaming (Broadcasting). Admin credentials are provided when you get the App. Admin is only allowed to create/have `only one` channel.

### `Implementation`

> * Admin can login from this screen by clicking on the Login Button.
> * Appropriate validations have been added for user email and password.
> * App uses No. 1 [API EndPoint](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/wiki/Node.js-Server#api-endpoints) to authenticate Admin.

2. ## **Channel Information**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Channel.jpeg" width="200" height="395"><br>

This is a Channel Information page, where the admin can see an already created channel and users authorized to access this channel. On this page user can do three things:
- **Edit the existing channel** 
- **Delete the existing channel** 
- **start broadcasting to the channel** 
Admin will land on this page after login if there is an already created Channel.

### `Implementation`

> * On clicking on edit Icon (Pencil icon) admin will be directed to [Edit Channel](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/wiki/LiveLIVE-Admin-App#createedit-channel) page (which is also Create channel page).
> * On clicking on Delete Icon (red Dustbin) the existing channel will be deleted and the user will be directed to [Create New Channel](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/wiki/LiveLIVE-Admin-App#createedit-channel) page (which is also Edit channel page).
> * On clicking on the START StREAM button admin will be directed to [BoradCasting]() Page and the device will start broadcasting the device camera.

### `Data Design` 
- If an admin is authenticated, API will respond with channel information ( channel name and authorized users). The app will show this information on this page using TextView (where the Channel name is shown with grey background) for channel name and [chips](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_chip_photo.jpeg) for authorized users.

3. ## **Create/Edit Channel**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_Stream.jpeg" width="200" height="395"><br> [Edit Channel](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_Stream.jpeg)<br>
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Create_New_User_admin.jpeg" width="200" height="395"><br> [Create Channel]()

Both above pages are actually implemented in a single activity.
- Admin will land on the Create Channel page after login if there is no previously created Channel.
- Admin will land on the Edit Channel page after Admin press the edit button on [Channel Information](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/wiki/LiveLIVE-Admin-App#channel-information) page.
On this page user can do three things:
- **Add an existing User** 
- **Edit existing channel Name** 
- **Create New User** 
- **Submit the current changes** (by clicking on the "EDIT STREAM" button)

### `Implementation`

> * Clicking on topmost TextView (where there is a hint "Channel Name" and background is grey), admin can change the channel name.
> * Entering an email address in "Enter Email" text input(EditText) and pressing the "ADD" button will hit the API to check if the given user email(user is already in the system) is present.
 - If yes, it will add that email under authorized users.
 - If no, it will throw an error saying "Please enter a valid user email address".
> * clicking on CREATE USER will take the user to [Create new User]() page.

### `Data Design`

- Channel name should never be empty. It can be the same as another admin's channel, as while creating a channel server will generate a new id for every new channel, so if the user edits the channel name channel id stays the same.
- The authorized user should be a minimum of 1, maximum of 4, and no duplicate users, failing this server will not allow to create/edit the channel.
- Pressing clicking on the "EDIT STREAM" button will check for the above-mentioned validations.


4. ## **Create User**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_User.jpeg" width="200" height="395"><br>

This activity will be called when an admin is trying to create a new user. Upon entering all valid information and uploading a user photo with one face only, a user can be successfully be created. 

### `Implementation`

> * In order to create a user, we need to provide the following information
 - name of user
 - age of user
 - email id of user
 - password for the user
 - image for the user
> * When clicking on the user image, a camera intent will be displayed where the user can click a photo and upload it as the user profile image. This image can be updated multiple times before user is created.
> * Finally, clicking the "Add User" button will create the new user is all the provided data is valid
> * Clicking the cancel button will just go back without saving the user 
> * If any of the fields are left empty while trying to create a user, an appropriate error will be displayed.

### `Data Design`

- The name of the user should be specified (should not be empty) in order to create a new user
- The age should be an integer with a value greater than 10. This means that a registered user should not be less than 11 years of age.
- A unique email id should be provided to create a new user. Upon not doing so, admin cannot proceed to create the new user.
- A password with a minimum length of 6 characters and maximum length of 20 characters needs to specified in order to create a user
- A valid user image should be present
- All these validations are done after admin clicks on "Add User" button.
- While uploading a photo the photo will be checked for a valid face. The clicked image should contain one and only one valid face to proceed further. If less than or greater than 1 valid faces are encountered, an error will be displayed and admin cannot proceed to creating the new user.
- This check will be done after a photo is clicked by the camera and is selected as the photo for the profile. 

5. ## **Start/Stop Broadcasting**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_start_broadcast.jpeg" width="200" height="395"><br>

This activity is called when an admin clicks on the "Start Stream" button on the channel info activity. It will start broadcasting video and audio content over the specific channel using the mobile camera. In this view, we have the option to flip between the front and rear camera to broadcast the video content. It also provides a button to "Stop Broadcast", which will stop streaming the audio and video content on that specific channel and return the admin to the channel info activity. 

### `Implementation`

For Broadcasting to a channel, App needs to create a localMedia Object of LocalMedia Class.
- LocalMedia object will prepare for getting local video feed from the camera and audio feed from the microphone.
- LocalMedia will prepare an encoder for encoding audio and video.
- LocalMedia will attach the output of the video feed to preview on-screen and also provide feeds(video and audio) to send on upstream (broadcast on the channel).

To use the LocalMedia object we need a Connection to the channel.
- To create a connection to the channel App uses the "Helper" object, which under the hood it uses [LiveSwitch SDK](https://help.frozenmountain.com/docs/liveswitch/clients/android)
- Helper object will only send the audio and video feed to the channel.
- Helper object will use the LocalMedia object and perform getting local media(video and audio feed) and setting them up(encoding) for upstream.
- Using LocalMedia Helper object App will send the video feed and audio and show it on screen.

### `Data Design`

There are many asynchronous tasks which can be briefly named as:
- registering the user
- joining the channel
- setting up a connection
- setting LocalMedia devices(inputs: camera and microphone)
- sending the media feeds to stream.

As these tasks depend upon each other we need an interface to manage the function calls.
For that, we created an interface in Helper Class and implemented it on "Activity".
As soon as a task is over it will call a function in "Activity" and which can then start the next task.


