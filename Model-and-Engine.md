# Story Map


# Engine Architecture
<img width="696" height="331" alt="The Clankers Engine Architecture drawio" src="https://github.com/user-attachments/assets/cfb3243f-ea17-43bf-9234-eb17ecd1081b" />

## User Frontend & Backend Request Handling
The user frontend is representative of the app itself that we are going to build. Our frontend communicates with other parts of the architecture such as the database and LLM by going through the Backend, which handles requests from the frontend and performs all business logic and interactions with other backend services before sending responses back to the frontend.

## LLM API, Trip Generation, & Landmark Identification
LLM API refers to the API for our LLM of choice (likely Gemini). The backend will be responsible for making requests to and handling responses from the LLM. The primary function for the LLM is to generate itineraries. To do this, a user will fill out a form with their trip details on the frontend when they go to create a new trip. This information will be passed from the frontend to the backend, and then formatted by the backend for the LLM to use. The LLM will then call tools as needed to generate itineraries for the user to choose from. The backend will also grab information on user preferences and include that information in trip generation prompts.

The LLM will also be used if the user wants to ask the LLM questions about their trips, in which case the backend will format a prompt with their trip information and question to provide context-informed responses. 

The LLM will also perform landmark identification by taking an image given by the user as well as location information from their phones location sensor.

## Authentication via OAuth
Authentication will be handled primarily using Google Sign-in which implements the OAuth protocol. The built-in Android credential manager will give us information about the user and an idToken from their Google account which can then be passed to the backend to identify each user. This idToken can then be sent in front-end requests to the backend to associate data with the user in the database.