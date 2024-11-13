# Bar Jumper Documentation Wiki

Hello world!

Welcome to the Bar Jumper documentation wiki! This wiki serves as a comprehensive guide to help you understand, set up, and use the various components of the Bar Jumper project. Below you'll find a layout to navigate through the documentation.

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
  - [Chat.js](#chatjs)
  - [Sidebar Component](#sidebar-component)
  - [User Context](#user-context)
  - [NavBar Component](#navbar-component)
  - [Location List Component](#location-list-component)
  - [Location Reviews Component](#location-reviews-component)
  - [Favorite Button Component](#favorite-button-component)
  - [Location Hours Bubble Component](#location-hours-bubble-component)
  - [Location Image Gallery Component](#location-image-gallery-component)
  - [Geofence Component](#geofence-component)
  - [User Parties Component](#user-parties-component)
  - [Profile Popup Component](#profile-popup-component)
  - [Party Card Component](#party-card-component)
  - [Location Parties Component](#location-parties-component)
- [API Reference](#api-reference)
- [FAQ](#faq)
- [Additional Resources](#additional-resources)

---

## Introduction

Bar Jumper is a map-based web application designed to help users discover and navigate between various bar locations on a night out. It provides detailed information about bars, including operating hours, distance from you, reviews, images, and more. Future implementations will allow users to chat with each other at locations, view other users at the bar, rank their favorite bars, and more. The app uses Firebase for user authentication and data management, Mapbox for map rendering, and React for the user interface.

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
- Displays details like open status, operating hours, distance, reviews, images, and more
- Utilizes `@turf/turf` for distance calculations
- Fully implemented to support all interactions and data displays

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

- Allows users to see the best-rated locations in their area
- React component that displays a list of locations with their ratings, indicated by stars
- Not fully implemented in its current state, but functional

### Chat.js

[Chat.js Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Chat.js)

- Allows users to send messages to other users
- Global, Private, and Group chatrooms are available
- User must be signed in to send chats

### Sidebar Component

[Sidebar Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Sidebar.js)

- Displays available page navigation for other features
- Uses React state to control visibility and content
- Supports dynamic content based on user interaction
- Not fully implemented in its current state, but functional

### User Context

[User Context Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/UsersContext.js)

- Provides a global state for managing user data
- Uses React Context API for sharing state across components
- Includes methods for fetching user-related data from Firebase

### NavBar Component

[NavBar Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/NavBar.js)

- Displays a navigation bar with links to different views and pages
- Handles theme changes and highlights active items
- Supports dynamic navigation based on user interaction

### Location List Component

[Location List Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/LocationList.js)

- Displays a searchable list of available bar locations
- Provides user-friendly interactions for selecting and viewing locations
- Includes a star rating feature using the `renderStars` utility function

### Location Reviews Component

[Location Reviews Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/LocationReviews.js)

- Allows users to read and add reviews for specific bar locations
- Integrates with Firebase to store and fetch review data
- Displays reviews with usernames, timestamps, and star ratings

### Favorite Button Component

[Favorite Button Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/FavoriteButton.js)

- Allows users to favorite or unfavorite a specific location
- Shows the count of favorites and indicates whether the user has favorited the location
- Interacts with Firebase to fetch and update favorite data for locations

### Location Hours Bubble Component

[Location Hours Bubble Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/LocationHoursBubble.js)

- Displays the operating hours for a selected location
- Indicates the open/closed status based on the current day and time
- Allows users to expand the view to see a full weekly schedule

### Location Image Gallery Component

[Location Image Gallery Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/LocationImageGallery.js)

- Displays a scrollable image gallery for a selected location
- Allows authenticated users to upload images to the gallery
- Interacts with Firebase to upload, store, and fetch image data

### Geofence Component



[Geofence Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/Geofence.js)



- Monitors user location and adds/removes user presence at specific locations

- Uses `@turf/turf` for geospatial distance calculations

- Updates Firestore with users' entry and exit data within geofences



### User Parties Component



[User Parties Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/UserParties.js)



- Manages user-created parties, including creation, display, and deletion

- Allows users to add friends, select locations, and set arrival details for each party

- Stores party data in Firestore and displays parties using the `PartyCard` component



### Profile Popup Component



[Profile Popup Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/ProfilePopup.js)



- Displays user profile information, friends list, and parties in a popup modal

- Allows viewing and removing friends and checking their online status

- Integrates with Firebase for real-time updates and user profile details



### Party Card Component



[Party Card Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/PartyCard.js)



- Renders individual party details in a card format

- Displays the party location, time, and list of invited friends

- Includes a delete button to remove the party from Firestore



### Location Parties Component



[Location Parties Component Documentation](https://github.com/AustinSAdams/Bar-Jumper/wiki/LocationParties.js)



- Displays a list of scheduled parties for a specified location

- Filters parties by location ID and renders them using `PartyCard` components

- Shows a placeholder message if no parties are scheduled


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
    - It's recommended to use Google's cloud console to modify Firebase, as it provides more options that speed up this process.
   - Navigate to the locations collection inside the bar-jumper database.
   - Select the latest location document (e.g., 'location6').
   - Click the 'document actions' button next to the document name, and click "Add similar document".
   - Make sure to replace ALL the duplicated document data with the new location's information.

3. **How can I customize the map style?**
    - Create a custom style in Mapbox Studio and obtain the style URL. They have plenty of documentation on the studio editor.
    - Update the `mapStyle` state in the `map.js` file with your new style URL using `setMapStyle()`.
    - If you want to add the style to be toggleable between others, add the new style URL to the existing style toggle logic using `toggleMapStyle()`.

## Additional Resources

- [Bar Jumper Website](https://bar-jumper.vercel.app/)
- [Mapbox Documentation](https://docs.mapbox.com/)
- [Firebase Documentation](https://firebase.google.com/docs/)

---