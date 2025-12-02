## Purpose

The Firestore database is used in our app as a way to authenticate users, save their account information, store metrics data, and create custom greetings for the Gemini API.

## Database Diagram

Diagram Here

## Collections and Documents

### Users

**Purpose**: This collection contains documents representing different users, containing info needed to save their login and collect data.  
**Document ID**: This is the automatically generated User ID to identify the specific document for each users account.  
**Document Structure**: Each document tracks the time it was created, user email, the number of logins to later sue for metrics, and the unique UID.  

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