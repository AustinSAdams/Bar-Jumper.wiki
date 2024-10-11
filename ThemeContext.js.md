# ThemeContext Documentation
## Overview
The ThemeContext component provides a React context for managing and theme data across the application. It uses createContext to create a context for theme information, and the ThemeProvider component applies current theme settings to any child component.
***

## Component Structure

### Exports

* themeProvider: A provider component that fetches and provides theme data to child components.
* useTheme: A variable used to call the useContext function

### State Variables
* themeContext: A context object created by `createContext`

### React Hooks
Two 'useEffect` hooks are used in this component
1. Loading Saveded Theme:
    * Calls on the localy stored theme data with `savedTheme`
    * Updates the theme state with `setTheme `
2. Setting new Saved Theme:  
    * Stores the current theme onto local memory with `localStorage.setItem` to then be called when the theme is used later

***
## Usage
The ThemeProvider component wrap any part of the application displaying the site webpage theme
### Example
To use themeContext in a component

```jsk
import localFont from "next/font/local";
import { ThemeProvider } from "./context/ThemeContext";
import "./globals.css"; // Global CSS styles
import Header from "./Header"; // Header component

// Define Geist Sans font
const geistSans = localFont({
  src: "./fonts/GeistVF.woff",
  variable: "--font-geist-sans",
  weight: "100 900",
});

// Define Geist Mono font
const geistMono = localFont({
  src: "./fonts/GeistMonoVF.woff",
  variable: "--font-geist-mono",
  weight: "100 900",
});

// Metadata for the application
export const metadata = {
  title: "Bar Jumper", // Page title
  description: "The efficient way to find the next bar on your crawl.", // Page description
  image:"/images/siteImage.jpg", // Page image
};

// Root layout component
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <ThemeProvider>
        <body className={`${geistSans.variable} ${geistMono.variable} antialiased`}> 
          <Header /> {/* Render Header component */} 
          {children} {/* Render child components */}
        </body>
      </ThemeProvider>
    </html>
  );
}