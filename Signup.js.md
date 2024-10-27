# Signup Component

The `Signup` component provides a user interface for creating a new account in the Bar Jumper application. It includes functionality for user registration, error handling, and password visibility toggling.

## Imports

```javascript
import React, { useState } from 'react';
import { useRouter } from 'next/navigation';
import { createPortal } from 'react-dom';
import { createAccount, CustomError } from '../api/firebase/firebase';
import { X } from 'lucide-react';
import './Signup.css';
```

## Props

- **onClose**: Function to close the signup overlay.
- **onLoginClick**: Function to switch back to the login overlay.

## State Variables

- **isSignupError**: String state to hold error messages related to signup. Default is `''`.
- **currentUser**: State to hold the current user object.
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

- **handleSignupClick**: Handles the signup logic when the signup button is clicked. It retrieves the username, email, and password, hashes the password, and attempts to create an account.

  ```javascript
  const handleSignupClick = async () => {
      let usernameInput = document.querySelector('.signup-textbox[placeholder="USERNAME"]');
      let emailInput = document.querySelector('.signup-textbox[placeholder="EMAIL"]');
      let passwordInput = document.querySelector('.signup-textbox[placeholder="PASSWORD"]');

      const username = usernameInput.value;
      const email = emailInput.value;
      const password = await hash(passwordInput.value);
      try {
          const user = await createAccount(email, password, username);
          router.push('/');
          onClose();
      } catch (err) {
          if (err instanceof CustomError) {
              setIsSignupError(err.message);
          } else {
              setIsSignupError("An unexpected error");
          }
      }
  };
  ```

- **dismissPopup(e)**: Closes the signup overlay when clicking outside of it.

## Rendered JSX

The component renders the signup layout using a portal. The layout includes:

- A close button.
- Input fields for username, email, and password, with a toggle for password visibility.
- An error message for signup errors.
- Buttons for signing up and returning to the login page.

### Example Usage

```javascript
<Signup onClose={handleClose} onLoginClick={handleLogin} />
```

## Styles

Custom styles are applied via `Signup.css`.
