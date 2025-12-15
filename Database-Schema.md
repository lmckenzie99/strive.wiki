## Purpose

The Firestore database is used in our app as a way to authenticate users, save their account information, store metrics data, and create custom greetings for the Gemini API.

## Collections and Documents

### Users

**Purpose**: This collection contains documents representing different users, containing info needed to save their login and collect data.  
**Document Structure**: Each document tracks the ```created_time```, ```email```, the ```login_count``` to later use for metrics, and the unique ```uid```.  

```
{
  "created_time": "November 6, 2025 at 11:34:32 AM UTC-5",  
  "email": "uriemail@email.com",  
  "login_count": 2,  
  "uid": "example UID" 
}
```

### Greetings For AI Prompt

**Purpose**: This collection contains documents for each unique greeting text to be used by our app's AI.    
**Document Structure**: Each document tracks which greeting message it is with a unique integer ID storing it in ```greeting_number```, and the greeting message itself is saved as a string called ```greeting_text```.  

```
{
  "greeting_number": 25
  "greeting_text": "Good to see you! How may I assist,"
}
```

### Nps Metrics

**Purpose**: This collection contains documents for each collected nps metrics from the user.  
**Document Structure**: Each document tracks the entered ```npsScore``` as an int from 1-10, and comment entered by the user, represented by ```npsScore```.  

```
{
  "npsComment": "This app is excellent and works great. "
  "npsScore": 10
}
```

### Goals

**Purpose**: This collection contains documents for each Goal set by users.  
**Document Structure**: Each document tracks the goals title and details as strings, along with the time created and whether or not it has been completed.  

```
{
  "completed": "false",  
  "created": "November 6, 2025 at 11:34:32 AM UTC-5",  
  "details": "Example details",  
  "title": "example title",  
  "user:" "example UID"
}
```
## Fields and Datatypes

### Users
**Details of Document Fields:**  
- ```created_time```(timestamp)
- ```email``` (string)
- ```login_count``` (number)
- ```uid``` (string)

### npsMetrics
**Details of Document Fields:**  
- ```npsComment```(string)
- ```npsScore``` (number)


### greetingsForAIPrompt
**Details of Document Fields:**  
- ```greeting_number```(number)
- ```greeting_text``` (string)

### goals
**Details of Document Fields:**  
- ```completed```(boolean)
- ```created``` (timestamp)
- ```details``` (string)
- ```title``` (string)
- ```user``` (string)

## JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Firestore Database Schema",
  "description": "Schema for app database including user authentication, metrics, AI greetings, and goals",
  "type": "object",
  "properties": {
    "users": {
      "type": "object",
      "description": "Collection containing user documents for authentication and account information",
      "patternProperties": {
        "^[a-zA-Z0-9_-]+$": {
          "type": "object",
          "properties": {
            "created_time": {
              "type": "string",
              "format": "date-time",
              "description": "Timestamp when the user account was created"
            },
            "email": {
              "type": "string",
              "format": "email",
              "description": "User's email address"
            },
            "login_count": {
              "type": "integer",
              "minimum": 0,
              "description": "Number of times the user has logged in"
            },
            "uid": {
              "type": "string",
              "description": "Unique user identifier"
            }
          },
          "required": ["created_time", "email", "login_count", "uid"],
          "additionalProperties": false
        }
      }
    },
    "greetingsForAIPrompt": {
      "type": "object",
      "description": "Collection containing greeting messages for the Gemini API",
      "patternProperties": {
        "^[a-zA-Z0-9_-]+$": {
          "type": "object",
          "properties": {
            "greeting_number": {
              "type": "integer",
              "minimum": 1,
              "description": "Unique identifier for the greeting message"
            },
            "greeting_text": {
              "type": "string",
              "description": "The greeting message text to be used by the AI"
            }
          },
          "required": ["greeting_number", "greeting_text"],
          "additionalProperties": false
        }
      }
    },
    "npsMetrics": {
      "type": "object",
      "description": "Collection containing NPS (Net Promoter Score) feedback from users",
      "patternProperties": {
        "^[a-zA-Z0-9_-]+$": {
          "type": "object",
          "properties": {
            "npsComment": {
              "type": "string",
              "description": "User's comment about their experience"
            },
            "npsScore": {
              "type": "integer",
              "minimum": 1,
              "maximum": 10,
              "description": "User's NPS score rating from 1-10"
            }
          },
          "required": ["npsComment", "npsScore"],
          "additionalProperties": false
        }
      }
    },
    "goals": {
      "type": "object",
      "description": "Collection containing user-created goals",
      "patternProperties": {
        "^[a-zA-Z0-9_-]+$": {
          "type": "object",
          "properties": {
            "completed": {
              "type": "boolean",
              "description": "Whether the goal has been completed"
            },
            "created": {
              "type": "string",
              "format": "date-time",
              "description": "Timestamp when the goal was created"
            },
            "details": {
              "type": "string",
              "description": "Detailed description of the goal"
            },
            "title": {
              "type": "string",
              "description": "Title of the goal"
            },
            "user": {
              "type": "string",
              "description": "UID of the user who created the goal"
            }
          },
          "required": ["completed", "created", "details", "title", "user"],
          "additionalProperties": false
        }
      }
    }
  },
  "additionalProperties": false
}
```