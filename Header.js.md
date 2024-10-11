# Header Component Documentation

## Overview
The `Header` component is a React functional component that serves as the top navigation bar for the application. 
It includes a button to toggle a sidebar menu, a button to show a login overlay, and conditional rendering based on login status. 
This component is intended to work with the `Sidebar` and `Login` components for enhanced functionality.

---

## Component Structure

### Imports
- **useState, useEffect (from `react`)**: Manages component state for toggling the sidebar, showing the login overlay, and tracking login status.
- **Sidebar**: Custom component that displays a sidebar navigation menu.
- **Login**: Custom component that shows a login overlay.

### State
- **sidebarIsOpen (boolean)**: Tracks whether the sidebar menu is open.
- **loginIsShown (boolean)**: Controls the visibility of the login overlay.
- **isLoggedIn (boolean)**: Tracks the login status of the user.

### Functions
- **toggleMenu**: Toggles the sidebar open/closed by inverting the `sidebarIsOpen` state.
- **showLoginOverlay**: Sets `loginIsShown` to `true`, displaying the login overlay.

---

## JSX Structure

### Main Container: `<header className="header">`
The root element of the component, encapsulating all header content.

1. **Sidebar Toggle Button**:
   - `<button className="header-left-button" onClick={toggleMenu}>`
     - A button that toggles the sidebar when clicked.
     - Contains an SVG icon styled as a hamburger menu.

2. **App Branding**:
   - `<div className="header-center-button">`
     - Displays the application name ("Bar Jumper") as a button.
     - Links back to the homepage.

3. **Login/Username Display**:
   - `<div className="header-right-button">`
     - Conditionally renders the `username` if the user is logged in.
     - Contains a button to show the login overlay, with an SVG icon depicting a user profile.

4. **Conditional Sidebar and Login Rendering**:
   - `{ sidebarIsOpen && <Sidebar isOpen={sidebarIsOpen} closeMenu={toggleMenu} /> }`
     - Conditionally renders the `Sidebar` component when `sidebarIsOpen` is `true`. 
     - Passes `toggleMenu` as a prop to close the sidebar.
   
   - `{ loginIsShown && <Login onClose={() => setLoginIsShown(false)} /> }`
     - Conditionally renders the `Login` component when `loginIsShown` is `true`. 
     - Passes a function to close the login overlay.

---

## Usage
To include the `Header` component at the top of any page, ensuring a consistent navigation experience across the app:

```jsx
import Header from './Header';

export default function MyApp() {
    return (
        <div>
            <Header />
            {/* Other components */}
        </div>
    );
}