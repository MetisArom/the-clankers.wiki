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

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Description |
|-----|-----|-----|
| model | JSON | The type of to query on the LLM endpoint |
| user | JSON | The identifier/name for the user sending the chat |
| messages | JSONArray | The list of messages the user has sent to this LLM to form context |
| itinerary | JSON | Context from the current user's itinerary |

## Get Chats
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## Get Friends List
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## Add/Remove Friend from Friends List
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## Accept/Reject Friend Request
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## Upload/Remove Photo
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

## Get Location GeoJSON Data
This endpoint allows users to submit a new itinerary. The API processes the itinerary form data and creates a new itinerary object in the system.

Endpoint: POST /itineraries

Request Parameters:
| Key| Container | Type | Description |
|-----|-----|-----|-----|
|  |  |  |  |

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