## Purpose

Explain the structure of the firebase database used in the app. 

## Database Diagram


## Collections and Documents

### Users

Purpose: This collection contains documents representing different users, containing info needed to save their login and collect data.  
Document Structure:  
```
{
  "created_time": "November 6, 2025 at 11:34:32 AM UTC-5",  
  "email": "uriemail@email.com",  
  "login_count": 2,  
  "uid": "example UID" 
}
```

### Greetings For AI Prompt

```
{
  "greeting_number": 25
  "greeting_text": "Good to see you! How may I assist,"
}
```

### Nps Metrics

```
{
  "npsComment": "This app is excellent and works great. "
  "npsScore": 10
}
```

## Fields and Datatypes

## JSON Schema