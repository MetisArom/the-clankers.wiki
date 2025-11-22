# Story Map
<img width="683" height="500" alt="The Clankers - TripView Story Map (1)" src="https://github.com/user-attachments/assets/30a6e183-e993-4dd5-8d9d-38bc59f85284" />

# Engine Architecture
<img width="696" height="331" alt="The Clankers Engine Architecture drawio" src="https://github.com/user-attachments/assets/cfb3243f-ea17-43bf-9234-eb17ecd1081b" />

## User Frontend & Backend Request Handling
The user frontend is representative of the Android app itself. Our frontend communicates with other parts of the architecture such as the database and LLM by going through the Backend, which handles requests from the frontend and performs all business logic and interactions with other backend services before sending responses back to the frontend.

## LLM API, Trip Generation, & Landmark Identification
LLM API refers to the API for our LLM of choice (likely Gemini). The backend is responsible for making requests to and handling responses from the LLM. The primary function for the LLM is to generate itineraries. To do this, a user fills out a form with their trip details on the frontend when they go to create a new trip. This information is then passed from the frontend to the backend and formatted by the backend for the LLM to use. The LLM then calls tools as needed to generate itineraries for the user to choose from. The backend also grabs information on user preferences to include that information in trip generation prompts.

The LLM is also used if the user wants to ask the LLM questions about their trips, in which case the backend formats a prompt with their trip information and question to provide context-informed responses. 

The LLM also performs landmark identification by taking an image given by the user as well as location information from their phones location sensor. The image of the landmark is saved locally to the user's device and the text returned by the LLM as well as a uuid referring to the stored image is stored in the database for retrieval later.

## Stop information using Google Places (New) API
Getting information about stops such as their rating, price range, hours, address, and Google Maps link is achieved by using the [Google Places (New) API](https://console.cloud.google.com/apis/library/places.googleapis.com). Whenever a stop object is created in the database by a network request, the backend request handling queries this API using the stop's latitude and longitude and receives information about that stop.

## Itinerary navigation using Google Maps SDK/OSRM API
When a user views a trip and receives the list of stops for that trip from the LLM/backend, the frontend uses the Google Maps SDK to plot each stop as a point on the map to show to the user. In our skeletal product, the backend also returns a polyline containing straight lines between all stops on the route to be visualized on the map. In the MVP, the backend calls the [OSRM API](https://project-osrm.org/docs/v5.24.0/api/#) to get a polyline consisting of the driving route between all points. 

## 

## Database
The backend uses a [database](https://www.postgresql.org/) for storing user and trip information. The backend communicates with this database using the [psycopg2](https://pypi.org/project/psycopg2/) package for Python.