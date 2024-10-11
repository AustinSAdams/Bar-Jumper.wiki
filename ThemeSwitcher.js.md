# ThemeSwitcher Documentation
## Overview
The ThemeSwitcher component provides a React context for changing theme data across the application. It uses createContext to create a context for theme information, and the ThemeProvider component provides current theme settings to any child component.
***

## Component Structure

### Exports

* ThemeSwitcher: A component used to change the current theme of a child component

### React Hooks
Two `useEffect` hooks are used in this component
1. Updates the theme data:
    * Stores the current theme onto local memory with `document.body.className` to then be called when the theme is used later
## JSX Structure
### Change Theme Button:
* `<button onClick={toggleTheme}>`
* Triggers the `toggleTheme` function to change the theme
***
## Usage
The ThemeSwitcher button component should be included in a component that is site facing
To use ThemeSwitcher in a component

```jsk
import { ThemeSwitcher } from './ThemeSwitcher.js';
const Sidebar = ({ isOpen, closeMenu }) => {
  // List of buttons and references to be added to menu.
  const sidebarItems = [
    { href: "./", label: "Home" },
    { href: "./bars", label: "Bars" },
    { href: "./chats", label: "Chats" },
    { href: "./rankings", label: "Rankings" },
  ];

  return (
    <aside className={`sidebar ${isOpen ? "open" : "closed"}`}>
    <button className="close-button" onClick={closeMenu}>
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            strokeWidth="2"
            strokeLinecap="round"
            strokeLinejoin="round"
        >
            <line x1="18" y1="6" x2="6" y2="18" />
            <line x1="6" y1="6" x2="18" y2="18" />
        </svg>
    </button>
    <nav>
        <ul>
        {sidebarItems.map((item) => (
            <li key={item.label}>
              <button className="sidebar-button" onClick={() => window.location.href = item.href}>
                {item.label}
              </button>
            </li>
        ))}
        </ul>
    </nav>
    <ThemeSwitcher />
    </aside>
  );
};

export default Sidebar;