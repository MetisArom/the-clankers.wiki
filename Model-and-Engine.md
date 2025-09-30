# Story Map
<img width="3739" height="2739" alt="The Clankers - TripView Story Map (1)" src="https://github.com/user-attachments/assets/30a6e183-e993-4dd5-8d9d-38bc59f85284" />

# Engine Architecture
<img width="696" height="331" alt="The Clankers Engine Architecture drawio" src="https://github.com/user-attachments/assets/cfb3243f-ea17-43bf-9234-eb17ecd1081b" />

## User Frontend & Backend Request Handling
The user frontend is representative of the Android app itself. Our frontend communicates with other parts of the architecture such as the database and LLM by going through the Backend, which handles requests from the frontend and performs all business logic and interactions with other backend services before sending responses back to the frontend.

## LLM API, Trip Generation, & Landmark Identification
LLM API refers to the API for our LLM of choice (likely Gemini). The backend is responsible for making requests to and handling responses from the LLM. The primary function for the LLM is to generate itineraries. To do this, a user fills out a form with their trip details on the frontend when they go to create a new trip. This information is then passed from the frontend to the backend and formatted by the backend for the LLM to use. The LLM then calls tools as needed to generate itineraries for the user to choose from. The backend also grabs information on user preferences to include that information in trip generation prompts.

The LLM is also used if the user wants to ask the LLM questions about their trips, in which case the backend formats a prompt with their trip information and question to provide context-informed responses. 

The LLM also performs landmark identification by taking an image given by the user as well as location information from their phones location sensor. The image of the landmark is saved locally to the user's device and the text returned by the LLM as well as a uuid referring to the stored image is stored in the database for retrieval later.

## Authentication via Google Credential Manager/Sign-in
Authentication is handled primarily using Google Sign-in which implements the OAuth protocol. The built-in Android credential manager gives us information about the user and an idToken from their Google account which is then passed to the backend to identify each user. This idToken can then be sent in front-end requests to the backend to associate data with the user in the database.

## Itinerary plotting using Google Maps SDK/Routes API
When a user creates an itinerary and receives a list of destinations from the LLM/backend, the frontend uses the Google Maps SDK to plot each destination as a point on the map to show to the user. In our skeletal product, the backend also returns a polyline containing straight lines between all destinations on the route to be visualized on the map. In the MVP, the backend calls the Google Routes API to get a polyline consisting of the driving route between all points, and will return that polyline instead of straight lines. An alternative for getting driving directions is [OSRM](https://project-osrm.org/docs/v5.24.0/api/#).

## Database
The backend uses a [database](https://www.postgresql.org/) for storing user and trip information. The backend communicates with this database using the [psycopg2](https://pypi.org/project/psycopg2/) package for Python.