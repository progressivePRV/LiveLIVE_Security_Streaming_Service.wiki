# **LiveLIVE Security Streaming Service**

## **API Design**

The API for this project allows an admin to login to the streaming app and create, edit and delete a streaming channel. Admin can also start and stop broadcasting on an existing channel. Another role available is the user role. A user can login into the viewing app using a two factor authentication. Upon login, a user can view their channels, search for them and mark their favorites. They can also start and stop viewing the channel broadcasts. The API uses MongoDB Atlas cloud database and Digital Ocean Ubuntu droplet for hosting our API.

Before any or some of this functionality is provided, this API will execute some custom middleware as discussed below:

### `Middleware`
**1. Connecting to Database:**

Before hitting any of the endpoints, our API needs to connect to our MongoDB Atlas database to retrieve/save/update data. This middleware will establish this connection with the database using a database URL before processing any request. If the connection is established, the request will forward to the intended endpoint or the next middleware (as suited for the specific case), otherwise an error response will be returned to the users specifying that the database connection cannot be established.

**2. Authenticating user:**

This middleware will execute only for users who are logged into the system using the login functionality. Whenever a user tries to access any of the endpoints, a JWT bearer token needs to be specified in the Authorization header in the request along with other endpoint specific data. This middleware will check for this token. If the token is not found in the request or has elapsed the duration of 1 hour/24 hours (token time to live depends upon mechanism used for login) since its issuance then an error response will be sent to the users with an appropriate response, otherwise on successful validation of the token, the API will then proceed to fulfill the request using the appropriate endpoint or go on to the next middleware as suited for the specific case. The JWT is created and validated in the API using jsonwebtoken library of node. There are two authorized roles in this system: admin and user. The admin token has 1 day time to live and the user token has 

**3. Authorizing user:**
This middleware will execute only for endpoints beginning with '/api/v1/user' pattern. It will make sure that users trying to use the endpoints with the mentioned pattern as essentially users by role, by checking for the user ID in the users collection.  

**3. Authorizing admin:**
This middleware will execute only for endpoints beginning with '/api/v1/admin' pattern. It will make sure that users trying to use the endpoints with the mentioned pattern as essentially admins by role, by checking for the admin ID in the channels collection.  

Let's now discuss the API end points in details:

### `API Endpoints`

| No.         | Verb                 | Endpoint |
| :---------  | :------------------- | :--------|
| 1 | GET | 206.81.0.65:3000/api/v1/login/admins |
| | | This endpoint allows an admin to login  to the |
| 2 | GET | 206.81.0.65:3000/api/v1/admin/profile |
| | | smxdcnds |
| 3 | POST | 206.81.0.65:3000/api/v1/admin/channels |
| | | smxdcnds |
| 4 | PUT | 206.81.0.65:3000/api/v1/admin/channels |
| | | smxdcnds |
| 5 | DELETE | 206.81.0.65:3000/api/v1/admin/channels |
| | | smxdcnds |
| 6 | GET | 206.81.0.65:3000/api/v1/admin/channels |
| | | smxdcnds |
| 7 | POST | 206.81.0.65:3000/api/v1/admin/users |
| | | smxdcnds |
| 8 | PUT | 206.81.0.65:3000/api/v1/admin/broadcasting |
| | | smxdcnds |
| 9 | POST | 206.81.0.65:3000/api/v1/admin/verifyFace |
| | | smxdcnds |
| 10 | GET | 206.81.0.65:3000/api/v1/admin/verifyUser?email=<email_id> |
| | | smxdcnds |
| 11 | GET | 206.81.0.65:3000/api/v1/login/users |
| | | smxdcnds |
| 12 | POST | 2206.81.0.65:3000/api/v1/user/verifyFace |
| | | smxdcnds |
| 13 | GET | 206.81.0.65:3000/api/v1/user/profile |
| | | smxdcnds |
| 14 | GET | 206.81.0.65:3000/api/v1/user/channels |
| | | smxdcnds |
| 15 | GET | 206.81.0.65:3000/api/v1/appConfig |
| | | smxdcnds |
| 16 | GET | 206.81.0.65:3000/api/v1/login/admins |
| | | smxdcnds |