# **LiveLIVE Admin App**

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

This is a Channel Information page, where admin can see already created channel and users authorised to acces this channel. On this page user has can do three things:
- **Edit the exixting channel** 
- **Delete the existing channel** 
- **start broadcasting to the channel** 
Admin will land on this page after login if there is an already created Channel.

### `Implementation`

> * On clicking on edit Icon (Pensil icon) admin will be directed to [Edit Channel]() page (which is also create channel page).
> * On clicking on Delete Icon (red Dustbin) the existing channel will be deleted and user will be directed to [Create New Channel]() page (which is also Edit channel page).
> * On clicking on START StREAM button admin will be directed to [BoradCasting]() Page and device will start boradcasting the device camera.

### `Data Design` 
- If admin is authenticated, api will respond with channel information ( channel name and authorised users). App will show this information on this page using TextView (where Channel name is shown with gray background) for channel name and [chips](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_chip_photo.jpeg) for authorized users.

3. ## **Create/Edit Channel**

### `Design`
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_Stream.jpeg" width="200" height="395"><br> [Edit Channel](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_Stream.jpeg)<br>
<img src="https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/blob/main/LiveImages/Admin_Create_Strea" width="200" height="395"><br> [Create Channel]()

Both above pages are actually implemented in a single activity.
- Admin will land on Create Channel page after login if there is no previously created Channel.
- Admin will land on the Edit Channel page after Admin press the edit button on [Channel Information](https://github.com/progressivePRV/LiveLIVE_Security_Streaming_Service/wiki/LiveLIVE-Admin-App#channel-information) page.
