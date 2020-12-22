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
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_Strea" width="200" height="395"><br> [Create Channel]()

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

3. ## **Create/Edit Channel**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_Stream.jpeg" width="200" height="395"><br>