# Header Component

The `Header` component serves as the navigation and authentication interface for the Bar Jumper application. It manages user authentication states and provides a dropdown menu for navigation options.

## Imports

```javascript
import { useEffect, useState, useRef } from "react";
import { useRouter } from "next/navigation";
import { useUser } from "../context/UserContext";
import { logUserOut } from "../api/firebase/firebase";
import Login from "./Login";
import Signup from "./Signup";
import './Header.css';
```

## State Variables

- **authView**: Determines which authentication overlay (login or signup) to display. Default is `"none"`.
- **userIsLoggedIn**: Boolean state indicating if the user is logged in. Default is `false`.
- **dropdownIsOpen**: Boolean state that tracks whether the dropdown menu is open. Default is `false`.

## References

- **router**: Next.js router for programmatic navigation.
- **user**: User context object obtained from `UserContext`.
- **dropdownRef**: Reference to the dropdown menu for detecting outside clicks.

## Dropdown Options

```javascript
const dropDownOptions = [
  { label: "Home", className: "dropdown-item", onClick: () => {navigateTo("/")} },
  { label: "Settings", className: "dropdown-item", onClick: () => {navigateTo("settings")} },
  { label: "Logout", className: "dropdown-logout", onClick: () => {onLogoutClick()} },
];
```

## Effects

- **User Authentication Effect**: Monitors changes in the `user` state to update `userIsLoggedIn`.

```javascript
useEffect(() => {
  if (user !== null) {
    setUserIsLoggedIn(true);
  } else {
    setUserIsLoggedIn(false);
  }
}, [user]);
```

- **Outside Click Effect**: Closes the dropdown when a click occurs outside of it.

```javascript
useEffect(() => {
  const handleClickOutside = (event) => {
    if (dropdownRef.current && !dropdownRef.current.contains(event.target)) {
      setDropdownIsOpen(false);
    }
  };
  document.addEventListener("mousedown", handleClickOutside);
  return () => document.removeEventListener("mousedown", handleClickOutside);
}, []);
```

## Functions

- **showLoginOverlay**: Displays the login overlay.
- **showSignupOverlay**: Displays the signup overlay.
- **hideAuthOverlay**: Hides the authentication overlay.
- **toggleDropdown**: Toggles the visibility of the dropdown menu.
- **onLogoutClick**: Logs the user out and updates the `userIsLoggedIn` state.
- **navigateTo**: Navigates to the specified page and toggles the dropdown.

## Rendered JSX

The component returns a header with the following structure:

- A button for the app's title.
- A user icon or username based on the login status.
- A dropdown menu for navigation options if the user is logged in and the dropdown is open.
- Conditional rendering for the login and signup overlays.

### Example Usage

```javascript
<Header />
```

## Styles

Custom styles are applied via `Header.css`.