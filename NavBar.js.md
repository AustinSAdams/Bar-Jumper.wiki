# NavBar Component Documentation

## Overview

The `NavBar` component is a navigation bar that allows users to navigate between different views or pages in the application. It provides buttons for switching popup views like "Map" and "Bars," as well as links to external pages like "Chat" and "Profile". The component is designed to be responsive to both theme changes and the active nav item.

## Terminology

- **Nav Item**: A clickable button within the navigation bar that takes users to a specific view or page.
- **Active Item**: The currently selected or active navigation item, visually highlighted to indicate the current page.

## Imports

- `React`: Library for building user interfaces.
- `Link`: A component from Next.js for navigating between different pages.
- **Icons**: `Map`, `List`, `Search`, `User`, `MessageSquare` from the `lucide-react` library for representing navigation items visually.
- `Navbar.css`: CSS file for styling the component.

## Component Structure

### States

- **No internal state**: The `NavBar` component relies on props passed down to it for determining the active item and theme.

### Properties

#### `NavBar` Component

- `theme` (string): Theme of the component, either `'dark'` or `'light'`.
- `activeItem` (string): Identifier for the currently active navigation item, used to visually highlight the active button.
- `onItemClick` (function): Callback function triggered when a navigation item is clicked, updating the active item in the parent component.

#### `NavItem` Sub-component

- `icon` (JSX): Icon to display in the navigation item.
- `label` (string): Text label for the navigation item.
- `isActive` (boolean): Determines if the current navigation item is active.
- `onClick` (function): Callback function triggered when the item is clicked.

## Render Logic

1. **Nav Items**: Renders a set of clickable buttons using the `NavItem` sub-component. Each item includes an icon and label, and its visual style is determined by the `isActive` prop.
2. **Theme Handling**: The component applies a `dark-mode` class when the `theme` prop is set to `'dark'`.
3. **Navigation Links**: Some items are wrapped in `Link` components from Next.js to enable client-side navigation to pages like "Chat" and "Profile."

## Implementation Details

### `NavBar` Component

This is the main navigation component that houses the individual navigation items.

#### Properties

- **`theme`**: Determines if the navigation bar uses dark or light mode styling.
- **`activeItem`**: The identifier for the currently active navigation item.
- **`onItemClick`**: A function that handles setting the active item when a navigation item is clicked.

#### Returns

- A JSX element representing the navigation bar. It includes a container with several `NavItem` components and links wrapped around specific items.

### `NavItem` Sub-component

A reusable component used to render individual items within the `NavBar`.

#### Properties

- **`icon`**: The icon to display in the navigation item.
- **`label`**: The label text to display alongside the icon.
- **`isActive`**: A boolean indicating whether the item is currently active.
- **`onClick`**: A function to execute when the item is clicked.

#### Returns

- A JSX button element styled with the appropriate classes based on whether it is active.

## CSS Classes

- `.navbar`: Base styling for the navigation bar container.
- `.dark-mode`: Styling applied when the theme is dark.
- `.navbar-content`: Container for the content within the navigation bar.
- `.nav-item`: Styling for individual navigation items, both button elements and links.
- `.active`: Styling for highlighting active navigation items.

## Usage Example

```jsx
import NavBar from './NavBar';

const App = () => {
  const [activeItem, setActiveItem] = useState('map');
  const handleItemClick = (item) => {
    setActiveItem(item);
  };

  return (
    <NavBar 
      theme="light" 
      activeItem={activeItem} 
      onItemClick={handleItemClick} 
    />
  );
};
```
- Made by: [Trey Ball](https://github.com/IIITreyIII)