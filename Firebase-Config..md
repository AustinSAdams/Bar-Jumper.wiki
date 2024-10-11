# Firebase Configuration and API Documentation

## Overview
This module is responsible for initializing Firebase and setting up a connection to Firestore. It includes a function to retrieve all documents from a specified Firestore collection. This module is essential for interacting with the Firestore database within the application.

---

## Configuration and Initialization

### Firebase Configuration
The `firebaseConfig` object contains the Firebase project's configuration, with environment variables used for sensitive information:
- **apiKey**: The API key for authenticating Firebase requests.
- **authDomain**: The authorized domain for Firebase authentication.
- **databaseURL**: The database URL (replace "DATABASE_NAME" with the actual database name).
- **projectId**: The unique identifier for the Firebase project.
- **storageBucket**: The storage bucket name for Firebase Storage.
- **messagingSenderId**: The sender ID for Firebase Cloud Messaging.
- **appId**: The unique identifier for the Firebase application.
- **measurementId**: The ID for Google Analytics measurement.

### Initialization
- **initializeApp(firebaseConfig)**: Initializes Firebase using the configuration object.
- **getFirestore(app)**: Initializes the Firestore database instance.

---

## Exported Functions

### getAllDocuments (async function)
Fetches all documents from a specified Firestore collection and returns them as an array of objects.

#### Parameters
- **colName** (`string`): The name of the Firestore collection to fetch documents from.

#### Returns
- **documents** (`array`): An array of document objects, each containing `id` and the data fields of the document.

#### Error Handling
- If an error occurs during data retrieval, the function logs the error to the console and throws an error with the message "Failed to fetch documents."

#### Example Usage
```javascript
import { getAllDocuments } from './path/to/firebase.js';

async function fetchData() {
  try {
    const users = await getAllDocuments('users');
    console.log(users);
  } catch (error) {
    console.error("Error fetching data:", error);
  }
}

fetchData();