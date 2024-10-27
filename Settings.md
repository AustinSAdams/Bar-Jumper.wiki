# User Settings Page

This component allows users to manage their profile settings, including updating their profile picture, username, password, logging out, and deleting their account. It also provides a toggle view for user and global settings.

## Imports

```javascript
"use client";
import './settings.css';
import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useUser } from '../context/UserContext';
import { 
    uploadImage, 
    updateUserDisplayName, 
    updateUserPassword, 
    logUserOut, 
    deleteAuthAccount 
} from '../api/firebase/firebase';
```

## Component: Page

### State Variables

- **authView**: Controls the current view (user or global).
- **isNotLoggedIn**: Indicates if the user is logged in.
- **confirmAuthDeletion**: Confirms if the user wants to delete their account.
- **selectedFile**: Stores the uploaded file for profile image.
- **newDisplayName**: Stores the new username.
- **newPassword**: Stores the new password.
- **errorMessage**: Stores any error messages.

### useEffect

Updates the authentication view based on the user's login status.

```javascript
useEffect(() => {
    if(user == null){
        setIsNotLoggedIn(true);
        setAuthView("none");
    } else {
        setIsNotLoggedIn(false);
        setAuthView('user');
    }
}, [user]);
```

### Functions

- **hash**: Hashes a string using SHA-256.
  
  ```javascript
  async function hash(string) {
      const utf8 = new TextEncoder().encode(string);
      const hashBuffer = await crypto.subtle.digest('SHA-256', utf8);
      const hashArray = Array.from(new Uint8Array(hashBuffer));
      const hashHex = hashArray
        .map((bytes) => bytes.toString(16).padStart(2, '0'))
        .join('');
      return hashHex;
  }
  ```

- **handleFileChange**: Updates the selected file state when a file is chosen.
  
  ```javascript
  const handleFileChange = (e) => {
      setSelectedFile(e.target.files[0]);
  };
  ```

- **handleSubmit**: Uploads the selected image when the form is submitted.

  ```javascript
  const handleSubmit = async (e) => {
      e.preventDefault();
      if(selectedFile){
          try{
              await uploadImage(selectedFile);
              window.location.reload();
          } catch(err) {
              setErrorMessage(err);
          }
      }
  };
  ```

- **handleUsernameUpdate**: Updates the user's display name.

  ```javascript
  const handleUsernameUpdate = async (e) => {
      e.preventDefault();
      try {
          await updateUserDisplayName(newDisplayName);
          window.location.reload();
      } catch(err) {
          setErrorMessage(err);
      }
  };
  ```

- **handlePasswordUpdate**: Updates the user's password.

  ```javascript
  const handlePasswordUpdate = async (e) => {
      e.preventDefault();
      try {
          const hashedPassword = hash(newPassword);
          await updateUserPassword(hashedPassword);
      } catch(err) {
          setErrorMessage(err);
      }
  };
  ```

- **handleLogoutClick**: Logs out the user and refreshes the page.

  ```javascript
  const handleLogoutClick = async () => {
      await logUserOut();
      window.location.reload();
  };
  ```

- **toggleDeletionConfirmation**: Toggles the confirmation prompt for account deletion.

  ```javascript
  const toggleDeletionConfirmation = () => {
      setConfirmAuthDeletion(!confirmAuthDeletion);
  };
  ```

- **handleRemoveAccount**: Deletes the user account.

  ```javascript
  const handleRemoveAccount = async () => {
      try {
          await deleteAuthAccount(user.uid);
          window.location.reload();
      } catch(err) {
          setErrorMessage(err);
      }
  };
  ```

- **handleToggleView**: Toggles between user and global views.

  ```javascript
  const handleToggleView = () => {
      setAuthView(authView === "user" ? "global" : "user");
  };
  ```

### JSX Structure

- **Main Container**: Includes navigation for toggling views and displays user settings when in the user view.

```javascript
return (
    <div className='main-box'>
        <nav className='nav-container'>
            <span className={authView === "global" ? "slider-label" : "slider-label-inactive"}>Global</span>
            <label className='switch'>
                <input 
                    type="checkbox" 
                    onChange={handleToggleView} 
                    checked={authView === "user"} 
                />
                <span className="slider"></span>
            </label>
            <span className={authView === "user" ? "slider-label" : "slider-label-inactive"}>User</span>
        </nav>
        { authView === 'user' && user && (
            <div className='user-settings'>
                <img src={user.photoURL} className='user-picture' alt="User Profile" />
                {/* Image upload form */}
                {/* Username update form */}
                {/* Email display */}
                {/* Password update form */}
                {/* Logout and delete account buttons */}
                {errorMessage && <p>{errorMessage}</p>}
            </div>
        )}
        { isNotLoggedIn && <p className='user-error'><br/>Please Login, Then Refresh The Page!</p> }
    </div>
);
```
