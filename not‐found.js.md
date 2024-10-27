# NotFound Component

This component is displayed when a user tries to access a non-existent page (404 error). It informs the user about the missing page and automatically redirects them to the homepage after a delay.

## Imports

```javascript
"use client";
import { useEffect } from 'react';
import Link from 'next/link';
```

## Component: NotFound

### useEffect Hook

- Sets up a timer that redirects the user to the homepage after 10 seconds.
- Clears the timer on component unmount.

```javascript
useEffect(() => {
    const timer = setTimeout(() => {
        window.location.href = '/';
    }, 10000);
    return () => clearTimeout(timer); 
}, []);
```

### JSX Structure

- **Main Container**: Displays a title, message, and a button linking back to the homepage.

```javascript
return (
    <div className="not-found-container">
        <h1 className="not-found-title">404 - Page Not Found</h1>
        <p className="not-found-message">
            Sorry, the page you are looking for does not exist.<br/> You will be redirected to the homepage in 10 seconds.
        </p>
        <Link href="/" className="not-found-link">
            <button className="not-found-button">Go to Homepage</button>
        </Link>
    </div>
);
```
