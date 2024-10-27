# Login Component

The `Login` component provides a user interface for logging in to the Bar Jumper application. It includes functionality for user authentication, error handling, and password visibility toggling.

## Imports

```javascript
import React, { useState, useEffect } from 'react';
import { createPortal } from 'react-dom';
import { loginWithCredentials, CustomError } from '../api/firebase/firebase';
import { X, CircleUser } from 'lucide-react';
import './Login.css';
```

## Props

- **onClose**: Function to close the login overlay.
- **onSignupClick**: Function to switch to the signup overlay.

## State Variables

- **isLoginError**: String state to hold error messages related to login. Default is `''`.
- **showPassword**: Boolean state to manage password visibility. Default is `false`.

## Functions

- **hash(string)**: Hashes a given string using SHA-256 and returns the hash in hexadecimal format.

  ```javascript
  async function hash(string) {
      const utf8 = new TextEncoder().encode(string);
      const hashBuffer = await crypto.subtle.digest('SHA-256', utf8);
      const hashArray = Array.from(new Uint8Array(hashBuffer));
      const hashHex = hashArray
        .map((bytes) => bytes.toString(16).padStart(2, '0'))
        .join('');
      return hashHex;
  };
  ```

- **handleLogin**: Handles the login logic when the login button is clicked. It retrieves the email and password, validates input, and attempts to log in the user.

  ```javascript
  const handleLogin = async () => {
      let emailInput = document.querySelector('.login-textbox[placeholder="EMAIL"]');
      let passwordInput = document.querySelector('.login-textbox[placeholder="PASSWORD"]');
      
      const email = emailInput.value;
      const password = await hash(passwordInput.value);
      
      if (email == '' || password == '') {
          setIsLoginError('Please fill in all fields.');
          return;
      }
      setIsLoginError('');
      try {
          await loginWithCredentials(email, password);
          emailInput.value = '';
          passwordInput.value = '';
          onClose();
      } catch (err) {
          if (err instanceof CustomError) {
              setIsLoginError(err.message);
          } else {
              setIsLoginError("An unexpected error occurred.");
          }
      }
  };
  ```

- **handleForgotPasswordClick**: Placeholder function for "Forgot Password" button logic.

  ```javascript
  const handleForgotPasswordClick = async () => {
      // FINISH LOGIC
  };
  ```

- **dismissPopup(e)**: Closes the login overlay when clicking outside the popup.

## Rendered JSX

The component renders the login layout using a portal. The layout includes:

- A close button.
- A user icon.
- Input fields for email and password, with a toggle for password visibility.
- An error message for login errors.
- Buttons for login, signup, and forgot password actions.

### Example Usage

```javascript
<Login onClose={handleClose} onSignupClick={handleSignup} />
```

## Styles

Custom styles are applied via `Login.css`.
