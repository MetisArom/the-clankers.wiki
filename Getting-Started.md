Below is a list of all 3rd-party tools, libraries, SDKs, and/or APIs our project we may rely on directly: 

* Google Maps / Navigation SDK: for interactive maps and trip destination information 
> * https://developers.google.com/maps/documentation
> * Google Maps Legacy Place API: https://developers.google.com/maps/documentation/places/web-service/overview
* * LLM API: Gemini (for handling prompts from user input (text, image, location data), image recognition, and generating responses)
> * https://ai.google.dev/api
* Google OAuth Provider: For authentication and user identification via email
> * https://developers.google.com/identity
* Google Routes/OSRM API: for getting driving directions between destinations
> * https://developers.google.com/maps/documentation/routes/compute-route-over
> * https://project-osrm.org/docs/v5.24.0/api/#
* PostgreSQL
> * backend database dependencies, https://www.postgresql.org/
# Dependencies
## Downloading Postgres
You must have a postgres server running locally in order to run TripView. Download version 18.0. Download links and instructions for postgres are below.:

On Windows: https://www.postgresql.org/download/windows/

- Run the provided installer
- Install all components
- Use any directories you want
- Use any superuser password you want
- Use port 5432
- Use default locale
We will create the database later.

On Mac:

- Run `brew install postgresql`

## Downloading and Configuring Android Studio

## Install Python 3

<!--## Acessing Postgres and Creating the Database
### Acessing the Postgres Shell on Windows
- Search `psql` in the start menu and select `SQL Shell (psql)`
- Hit Enter for Server [localhost], Database [postgres], Port [5432], and Username [postgres]
    - If any of the values in brackets are not the same on your machine, enter the corresponding value.
- Type in the password you set for user `postgres` during setup-->

# Environment Setup
## Clone the Repository

## Setup Python venv

### Creating the Database
Once you're in the postgres shell, run the commands `CREATE DATABASE tripview;` and `\c tripview;` to connect to the tripview database.

## Open Project in Android Studio

# Run the App

## Running the Backend

## Building and Running Frontend in Android Studio