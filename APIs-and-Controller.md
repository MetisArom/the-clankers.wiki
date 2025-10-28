# API

## USER ENDPOINTS

### Create User
This endpoint allows new users to register by creating a user account with a username, password, and optional personal preferences. The password is securely hashed before storage, and a JWT access token is generated upon successful registration.

Endpoint: POST /create_user

Key | Container | Description
-- | -- | --
username | JSON | Unique username for the user (case-insensitive)
password | JSON | Plaintext password that will be hashed
fullname | JSON | User’s full name
likes | JSON | (Optional) User’s general travel likes/preferences
dislikes | JSON | (Optional) User’s general travel dislikes/preferences

Response:
Returns a JSON object containing a success message, JWT access token, and user details.

Response Format:
```json
{
        "message": "User created successfully",
        "access_token": access_token,
        "user": {
            "id": new_user.user_id,
            "username": new_user.username,
            "firstname": new_user.firstname,
            "lastname": new_user.lastname,
            "likes": new_user.likes,
            "dislikes": new_user.dislikes
        }
}
```

### Login User
This endpoint authenticates a user by verifying their username and password. Upon successful authentication, it generates a new JWT token for authorization in future requests.

Endpoint: POST /login

Key | Container | Description
-- | -- | --
username | JSON | Registered username of the user
password | JSON | Password associated with the username

Response:
Returns a JSON object with the login success message, JWT token, and basic user info.

Response Format:
```json
{
        "message": "Login successful",
        "access_token": access_token,
        "user": {
            "id": user.user_id,
            "username": user.username,
            "firstname": user.firstname,
            "lastname": user.lastname,
            "likes": user.likes,
            "dislikes": user.dislikes
        }
    }
```

### Edit User Info
Allows authenticated users to update specific personal information fields such as first name, last name, likes, and dislikes.

Endpoint: POST /edit_user

Authorization: Requires valid JWT token in header

Authorization: Bearer <access_token>

Key | Container | Description
-- | -- | --
firstname | JSON | User’s first name
lastname | JSON | User’s last name
likes | JSON | Updated user travel likes/preferences
dislikes | JSON | Updated user travel dislikes/preferences

Response:
Returns updated user information and confirmation message.

Response Format:
```json
{
        "message": "User updated successfully",
        "user": {
            "id": user.user_id,
            "username": user.username,
            "firstname": user.firstname,
            "lastname": user.lastname,
            "likes": user.likes,
            "dislikes": user.dislikes
        }
    }
```

## FRIENDSHIP ENDPOINTS

### Get Friends and Requests
Retrieves the user’s list of confirmed friends and any pending incoming or outgoing friend requests.

Endpoint: GET /friends

Authorization: Requires JWT token

Response:
Returns three arrays — confirmed friends, incoming requests, and outgoing requests.

Response Format:
```json
{
        "friends": {
                "user_id": other_user.user_id,
                "username": other_user.username,
                "firstname": other_user.firstname,
                "lastname": other_user.lastname
            },
           ...
        "incoming_requests": {
                "user_id": other_user.user_id,
                "username": other_user.username,
                "firstname": other_user.firstname,
                "lastname": other_user.lastname
            },
            ...
        "outgoing_requests": {
                "user_id": other_user.user_id,
                "username": other_user.username,
                "firstname": other_user.firstname,
                "lastname": other_user.lastname
            },
            ...
}
```

### Send Friend Request
Allows the authenticated user to send a friend request to another user.

Endpoint: POST /friends/request

Authorization: Requires JWT token

Key | Container | Description
-- | -- | --
user_id | JSON | The user ID of the person to send a friend request to

Response:
Returns a confirmation message when the request is successfully sent.



##  Send Itinerary Form
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and sends it to an LLM agent within the backend, then processes the output to create a new itinerary object within the current trip object.

Endpoint: POST /make-itinerary

Request Parameters:
Form including destinations, dates, price ranges, number of itineraries to generate, and more user preferences
| Key| Container | Description |
|-----|-----|-----|
| user_id | Multipart Form | Unique user identifier |
| destinations | Multipart Form | List of geographic locations of interest |
| date_start | Multipart Form | Date user wants to begin travel on |
| date_end | Multipart Form | Date user wants to begin end on |
| price_limit | Multipart Form | Total spending limit a user has for the trip |

## Get Itineraries
This endpoint allows users to obtain itineraries. Activated either when looking at archived itineraries or selecting 

Endpoint: GET /itineraries

Request Parameters:
| Key| Container | Description |
|-----|-----|-----|
| count | JSON | The number of itineraries to retrieve |
| type | JSON | Determines if retrieved itineraries are active, archived, or all |

## Send Chat to LLM
This endpoint allows users to communicate with an LLM chatbot to get purely informational context about their current itinerary to make better decisions and learn more.

Endpoint: POST /chat

Request Parameters:
| Key| Container | Description |
|-----|-----|-----|
| model | JSON | The type of to query on the LLM endpoint |
| user | JSON | The identifier/name for the user sending the chat |
| messages | JSONArray | The list of messages the user has sent to this LLM to form context |
| itinerary | JSON | Context from the current user's itinerary |
| timestamp | JSON | The time the chat was sent |

## Get Chats
This endpoint serves as the source for a chatting stream between two individuals. Primarily used to facilitate the chatting stream between the user and the LLM agent to refine generated itineraries.

Endpoint: GET /chat

Request Parameters:
| Key | Container | Description |
|-----|-----|-----|
| user | JSON | The sender of chats |
| receiver | JSON | The receiver of chats |

## Upload/Remove Photo
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /photos

Request Parameters:
| Key| Container | Description |
|-----|-----|-----|
| image | Multipart form | The image the user took and uploaded |
| location | GeoJSON | Location data from user's device used to locate them as added context |
| query | JSON | The questions or info the user is looking for. Can be left blank |

# Third-Party APIs

## Gemini Image Recognition
https://ai.google.dev/gemini-api/docs/image-understanding
This endpoint allows for using the Gemini LLM to perform image recognition to facilitate landmark context from uploaded user images.

Endpoint: POST /v1beta/models/gemini-2.5-flash:generateContent

Request Parameters:
| Key| Container | Description |
|-----|-----|-----|-----|
| model | JSON | The model to use for image recognition |
| contents | JSONArray | the inputs to feed towards the Gemini model, including the image and queries |

## OSRM Routing
This endpoint allows user to obtain routing information with a number of parameters to manage their trip.
https://project-osrm.org/docs/v5.5.1/api/#nearest-service
Endpoint: GET /route/v1/

Request Parameters:
| Key| Container | Description |
|-----|-----|-----|
| alternatives | URL | Boolean for searching for alternative routes is allowed |
| steps | URL | Boolean for returning steps for each route leg |
| annotations | URL | Boolean for returning metadata for each coordinate along route geometry |
| geometries | URL | Determine format of returned route, either polyline, polyline6, or geojson |
| overview | URL | Determines level of detail of overview geometry |
| continue_straight | URL | Option for making routes as direct as possible even if slower |

## Google Maps Legacy Place Details API
https://developers.google.com/maps/documentation/places/web-service/legacy/details
This endpoint allows users to receive detailed information for the places along their itinerary including.

Endpoint: GET /maps/api/place/details/output?parameters

Request Parameters:
| Key| Container | Description |
|-----|-----|-----|
| output | URL | The output type to receive, either JSON or XML |
| place_id | URL | A text identifier to uniquely identify a place |
| fields | URL | Comma separated list of types of place data info to return |
| language | URL | The language to return place data info in |
| region | URL | The region code specified as ccTLD |
| reviews_no_translations | URL | Boolean to determine if review translations should be disabled or not |
| reviews_sort | URL | The sorting method to use for displaying reviews |
| sessiontoken | URL | A random string identifies the autocomplete session for billing |
