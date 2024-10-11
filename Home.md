# Bar Jumper Documentation Wiki

Hello world!

Welcome to the Bar Jumper documentation wiki! This wiki serves as a comprehensive guide to help you understand, set up, and use the various components of the Bar Jumper project. Below you'll find a  layout to navigate through the documentation.

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Project Architecture](#project-architecture)
- [Component Documentation](#component-documentation)
  - [Firebase Configuration](#firebase-configuration)
  - [Header Component](#header-component)
  - [Location Popup](#location-popup)
  - [Login Component](#login-component)
  - [Map.js](#mapjs)
  - [Rankings.js](#rankingsjs)
  - [Sidebar Component](#sidebar-component)
  - [User Context](#user-context)
- [API Reference](#api-reference)
- [FAQ](#faq)
- [Additional Resources](#additional-resources)

---

## Introduction

Bar Jumper is a map-based web application designed to help users discover and navigate between various bar locations on a night out. It provides detailed information about bars, including, hours of operation, distance from you, etc. Future implementations will allow Users to chat with each other at locations, view other users at the bar, rank their favorite bars, and more. The app uses Firebase for user authentication and data management, Mapbox for map rendering, and React for the user interface.

## Getting Started

Follow these steps to set up the project:

1. **Prerequisites**
   - Node.js and npm installed
   - Mapbox API key
   - Firebase project set up with Firestore

2. **Installation Instructions**
   - Clone the repository
   - Run `npm install` to install dependencies
   - Configure Firebase and Mapbox (see [Firebase Configuration](#firebase-configuration))

3. **Configuration**
   - Set up environment variables for Mapbox and Firebase
   - Update `firebaseConfig` and Mapbox access token in the `.env` file

4. **Running the Project Locally**
   - Run `npm start` to start the development server
   - Access the application at `http://localhost:3000`

5. **Deployment Instructions**
   - Deploy on Vercel or similar hosting platforms
   - Configure CORS settings in Firebase for secure API access

## Project Architecture

Bar Jumper is built as a modular structure with the following main components:

- **Frontend**: React-based, utilizing Next.js for server-side rendering and routing
- **Map Rendering**: Mapbox GL JS for interactive map functionality
- **Backend**: Firebase Firestore for data storage and real-time updates
- **Authentication**: Firebase Authentication for user management
- **State Management**: React Context API for global state (e.g., Users Context)

## Component Documentation

 Documentation glossary for individual components:

### Firebase Configuration

[Firebase Configuration Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Firebase-Config.)

- Setting up Firebase credentials and environment
- Configuring Firestore for data storage
- Implementing authentication using Firebase Auth

### Header Component

[Header Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Header.js)

- Displays header container with app name in center
- Handles user login/logout state
- Expandability for adding new routes

### Location Popup

[Location Popup Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/locationPopup.js)

- Provides information about selected locations
- Displays details like open status, operating hours, and distance
- Utilizes `@turf/turf` for distance calculations
- Not fully implemented in its current state, but functional.

### Login Component

[Login Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Login.js)

- User authentication flow with Firebase.
- Error handling for login failures.
- Integration with the global state for authentication management.

### Map.js

[Map.js Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/map.js)

- Handles the map initialization and rendering with Mapbox
- Manages location markers and interactive map features
- Provides custom layers and controls for improved functionality

### Rankings.js

[Rankings.js Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Rankings.js)

- Allows users to see the best rated locations in their area
- React component that displays a list of locations with their ratings, indicated by stars
- Not fully implemented in its current state, but functional

### Sidebar Component

[Sidebar Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Sidebar.js)

- Displays available page navigation for other features
- Uses React state to control visibility and content
- Supports dynamic content based on user interaction
- Not fully implemented in its current state, but functional.

### User Context

[User Context Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/UsersContext.js)

- Provides a global state for managing user data
- Uses React Context API for sharing state across components
- Includes methods for fetching user-related data from Firebase

## API Reference

### Mapbox API

- Used for map rendering and geolocation services
- API calls for fetching bar locations and map tiles

### Firebase Firestore

- Data storage for user information and bar details
- Supports real-time updates and querying of documents


## FAQ

1. **Why is the map not loading?**
   - Make sure your Mapbox API token is correctly configured in the `.env` file, along with the correct Style URLs.
   - Check console for warnings and errors

2. **How do I add a new bar location?**
    - It's recommended to use googles cloud console to modify firebase, as it provides more options that speed up this process.
   - Navigate to the locations collection inside the bar-jumper database
   - Select the latest location document (ex. 'location6').
   - Click the 'document actions' button next to the document name, and click "Add similar document".
   - Make sure to replace ALL the duplicated document with the new locations information.

3. **How can I customize the map style?**
    - Create a custom style in Mapbox Studio and obtain the style URL. They have plenty of documentation on the studio editor.
    - Update the mapStyle state in the map.js file with your new style URL `setMapStyle()` .
    - If you want to add the style to be toggleable between others, add the new style URL to the existing style toggle logic `toggleMapStyle()` .

## Additional Resources

- [Bar Jumper Website](https://bar-jumper.vercel.app/)
- [Mapbox Documentation](https://docs.mapbox.com/)
- [Firebase Documentation](https://firebase.google.com/docs/)

---

_This documentation is updated regularly to reflect new features and changes to the Bar Jumper project._

