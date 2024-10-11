# Login Component Documentation

## Overview
The `Login` component is a modal-style login form that allows users to enter their username and password. 
It includes error handling for empty input fields and basic structure for additional actions like "Signup" and "Forgot Password." 
The component uses `SHA-256` hashing for password security before submission.

---

## Component Structure

### Props
- **onClose (function)**: A function to close the login modal when the close button is clicked.

### State Variables
- **isLoginError (boolean)**: Tracks whether the login submission has empty fields, displaying an error message if needed.

---

## Functions

### handleLogin (async function)
Handles the login process by:
1. Accessing the username and password input fields.
2. Retrieving the values of these inputs.
3. Hashing the password using the `hash` function.
4. Checking for empty fields and setting the `isLoginError` state accordingly.
   
> **Note:** The actual login validation logic is currently incomplete.

### hash (async function)
Hashes a given string (password) using the `SHA-256` algorithm and returns the hash as a hexadecimal string.

**Parameters**:  
- `string (string)`: The string to be hashed.

### handleSignupClick (function)
Placeholder for handling signup logic. Currently, this function does not contain logic.

### handleForgotPasswordClick (function)
Placeholder for handling password recovery logic. Currently, this function does not contain logic.

---

## JSX Structure

### Main Container: `<div className="login">`
Wraps all elements of the login modal, providing styling and structure for the login form.

1. **Close Button**:
   - `<button className="close-login-button" onClick={onClose}>`
     - Calls the `onClose` prop to close the login modal.
     - Contains an SVG “X” icon for visual feedback.

2. **Login Content**:
   - **User Icon**: 
     - A placeholder user icon represented by an SVG circle and path inside a larger `<div className="login-content">` wrapper.
   
   - **Username & Password Inputs**:
     - Two input fields for username and password with placeholders "USERNAME" and "PASSWORD."
   
   - **Login Button**:
     - `<button className="login-button" onClick={() => {handleLogin()}}>Login</button>`
     - Triggers the `handleLogin` function upon click.

3. **Additional Actions**:
   - **Signup Button**:
     - `<button className="signup-button" onClick={() => {handleSignupClick}}>Signup</button>`
     - Placeholder button for signup action. Calls `handleSignupClick` on click.
   
   - **Forgot Password Button**:
     - `<button className="forgot-password-button" onClick={() => {handleForgotPasswordClick}}>Forgot Password</button>`
     - Placeholder button for the "Forgot Password" action. Calls `handleForgotPasswordClick` on click.

---

## Usage
The `Login` component can be added to any page where a login overlay is needed. 
Control its visibility by passing an `onClose` function to hide the modal when needed.

### Example
To use the `Login` component:
```jsx
import Login from './Login';

function App() {
    const [loginIsShown, setLoginIsShown] = useState(false);

    return (
        <div>
            <button onClick={() => setLoginIsShown(true)}>Open Login</button>
            {loginIsShown && <Login onClose={() => setLoginIsShown(false)} />}
            {/* Other components */}
        </div>
    );
}