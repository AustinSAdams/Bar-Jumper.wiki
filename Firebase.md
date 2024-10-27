# Firebase API Functions

This module provides various functions to interact with Firebase services, including Firestore, Authentication, and Storage. It also defines a custom error class for better error handling.

## Imports

```javascript
import { db, auth, storage } from "./firebaseConfig";
import { collection, getDocs } from "firebase/firestore"; 
import { 
  createUserWithEmailAndPassword, 
  updateProfile, 
  updatePassword, 
  signInWithEmailAndPassword, 
  signOut, 
  deleteUser 
} from "firebase/auth";
import { 
  ref, 
  uploadBytes, 
  getDownloadURL, 
  deleteObject, 
  listAll 
} from "firebase/storage";
```

## CustomError Class

This class extends the built-in `Error` class to provide custom error messages.

```javascript
class CustomError extends Error {
  constructor(message){
    super(message);
    this.name = "Error";
  }
}
export { CustomError };
```

## Functions

### getAllDocuments

Retrieves and returns all documents from a specified Firestore collection.

- **Parameters**: 
  - `colName` (string): The name of the collection.
- **Returns**: 
  - Array of documents, each with an `id` and the document data.
- **Throws**: 
  - `CustomError` if fetching fails.

```javascript
export async function getAllDocuments(colName) {
  // Implementation
}
```

### createAccount

Creates a new user account with email and password, and updates the user's profile with a display name and default image URL.

- **Parameters**: 
  - `email` (string): User's email address.
  - `password` (string): User's password.
  - `username` (string): User's display name.
- **Returns**: 
  - User object.
- **Throws**: 
  - `CustomError` for existing email.

```javascript
export async function createAccount(email, password, username) {
  // Implementation
}
```

### deleteAuthAccount

Deletes the current user's authentication account and associated storage contents.

- **Parameters**: 
  - `uid` (string): User ID of the account to delete.
- **Throws**: 
  - `CustomError` if deletion fails.

```javascript
export async function deleteAuthAccount(uid) {
  // Implementation
}
```

### loginWithCredentials

Logs in a user with their email and password.

- **Parameters**: 
  - `email` (string): User's email address.
  - `password` (string): User's password.
- **Throws**: 
  - `CustomError` for invalid credentials.

```javascript
export async function loginWithCredentials(email, password) {
  // Implementation
}
```

### logUserOut

Logs out the current authenticated user.

- **Throws**: 
  - `CustomError` if logout fails.

```javascript
export async function logUserOut() {
  // Implementation
}
```

### uploadImage

Uploads a user's profile image to Firebase Storage and updates the user's profile with the new photo URL.

- **Parameters**: 
  - `file` (File): The image file to upload.
- **Throws**: 
  - `CustomError` if upload fails.

```javascript
export async function uploadImage(file) {
  // Implementation
}
```

### updateUserDisplayName

Updates the display name of the current user.

- **Parameters**: 
  - `newDisplayName` (string): The new display name.
- **Throws**: 
  - `CustomError` if updating fails.

```javascript
export async function updateUserDisplayName(newDisplayName) {
  // Implementation
}
```

### updateUserPassword

Updates the password for the current user.

- **Parameters**: 
  - `newPassword` (string): The new password.
- **Throws**: 
  - `CustomError` if updating fails.

```javascript
export async function updateUserPassword(newPassword) {
  // Implementation
}
```
