# API

## Send Itinerary Form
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
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## OSRM Routing
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## Google Maps Legacy Place API
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## Google Credential Manager
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |