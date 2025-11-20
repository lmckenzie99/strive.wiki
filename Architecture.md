# Architecture Documentation 
## Purpose

This document provides an overview of the architecture of the Strive app, showing and explaining both the frontend and backend aspects. It highlights the structure, major components, libraries, and tools used to ensure the app delivers a user friendly experience. Additionally, it explains how these components interact with each other.

## Architecture Diagram

Future diagram goes here

<img width="1400" height="837" alt="Screenshot 2025-11-13 at 11 39 20 AM" src="https://github.com/user-attachments/assets/7395b174-68d7-4015-bdc5-23ab4686499d" />


## Frontend Architecture

The frontend of the Strive is built using FLutterflow, a visual development tool that simplifies the coding process in Datrt by usng modulars and widgets. This architecture is designed for easy scalability and collaboration among developers.

### Major Components

**Pages** - the pages show each different screen within the application, which is built out using the widgets and components provided within Flutterflow.

**Button Widgets** - Button Widgets are most common within the app, used for navigation among screens and submission of test fields.

**Textfield Widgets** - Textfields widgets are used within the app to allow users to type and submit forms, including login information.

**Dropdown Widget** - Used within the app to allow users to select a timeframe to analyze, between three options

**UI Design**

### Libraries and Tools

- **Flutterflow:** Used for the UX / backend connection of the apps between widgets

- **Figma:** Used for UI design of the app, along with building basic wireframe

### Interaction with Backend

The frontend interacts with backend through user "authentication during the creation and storage of login information. Also, it interacts with the API GET calls for both plaid and gemini API, where graph, account information, and AI suggestions will be returned.

## Backend Architecture

Most key functionalities within the backend architecture comes from firebase, which automatically collects app metrics and performs user authentication.

### Key Components

- Firebase

- Plaid API

- Gemini API

### User Authentication

User Authentification in Strive is handled by firebase, which sec urly stores and authenticates passwords

### Firebase Analytics
### Interaction with Frontend
## Summary  