# Sidebar Component Documentation

## Overview
The `Sidebar` component is a functional React component that serves as a collapsible side navigation menu. It includes a list of navigation buttons and a close button. The component conditionally applies styles based on the `isOpen` prop and uses `closeMenu` to control the sidebar's visibility.

---

## Component Structure

### Props
- **isOpen (boolean)**: Determines whether the sidebar is displayed (`true`) or hidden (`false`).
- **closeMenu (function)**: Function to close the sidebar when the close button is clicked.

### Variables
- **sidebarItems (array)**: An array of objects representing the navigation links in the sidebar. Each object contains:
  - `href`: The URL path for the navigation link.
  - `label`: The text displayed on the button.

---

## JSX Structure

### Main Container: `<aside className={`sidebar ${isOpen ? "open" : "closed"}`}>`
The root element of the component, which dynamically applies a class based on the `isOpen` state. This allows for style adjustments for the open and closed states.

1. **Close Button**:
   - `<button className="close-button" onClick={closeMenu}>`
     - Triggers the `closeMenu` function to hide the sidebar.
     - Contains an SVG icon styled as an “X” to indicate a close action.

2. **Navigation List**:
   - `<nav>`: The container for the list of navigation links.
   - `<ul>`: An unordered list that holds each navigation item.
   - `sidebarItems.map(...)`: Iterates over the `sidebarItems` array to render each item as a list item (`<li>`).
     - Each list item contains a button with the `label` as text and a click event that changes `window.location.href` to the corresponding `href`.

---

## Usage
The `Sidebar` component can be included in any layout where a collapsible side menu is needed. It relies on an external control mechanism (such as a button in a parent component) to toggle its `isOpen` prop.

### Example
To use the `Sidebar` component:
```jsx
import Sidebar from './Sidebar';

function App() {
    const [sidebarIsOpen, setSidebarIsOpen] = useState(false);

    return (
        <div>
            <button onClick={() => setSidebarIsOpen(!sidebarIsOpen)}>Toggle Sidebar</button>
            <Sidebar isOpen={sidebarIsOpen} closeMenu={() => setSidebarIsOpen(false)} />
            {/* Other components */}
        </div>
    );
}