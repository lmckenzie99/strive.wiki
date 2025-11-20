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
The backend of Strive is built using Firebase services, providing secure user authentication and data storage, along with integrations to Plaid API and Gemini API. This architecture enables real-time data synchronization and secure management of financial information.

### Major Components
**Firebase Authentication** - Handles user registration, login, and session management using email/password authentication. Manages user credentials and metrics throughout the application.  

**Cloud Firestore** - NoSQL database that stores user profile data, spending goals, and other user data. Organized in collections and documents for efficient querying.  

**Plaid API** - Connects to users' bank accounts to retrieve transaction data and account balances. Provides real-time access to financial data for spending analysis.  

**Gemini API** - Generates AI-powered personalized budgeting recommendations and financial guidance based on user spending patterns and habits, will be able to give insights to the users on how altering a habit will save money in the long run.  

### Libraries and Tools

- **Firebase SDK**: Used for authentication and database operations. 
- **Plaid SDK**: Used for secure bank connections and transaction retrieval, handles account security for us along with providing sandbox accounts.  
- **Google Gemini API**: Used for AI-driven financial insights and recommendations. 

### Interaction with Frontend

The backend interacts with the frontend through Firebase Authentication for user login and session management. Cloud Firestore provides real-time data synchronization for user profiles, transactions, and spending summaries. Plaid API integration returns bank account information and transaction history to display in Detailed View and Trends screens, along with providing the AI information to analyze. Gemini API processes user spending data and returns personalized budgeting tips displayed on the Guidance screen.