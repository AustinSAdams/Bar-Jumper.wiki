# LocationHoursBubble Component Documentation

## Overview

The `LocationHoursBubble` component displays the operating hours for a specific location. It shows the current open/closed status and allows users to expand the view to see the complete weekly schedule. The component is designed to be responsive to the current day and time, indicating whether the location is currently open or closed.

## Terminology

- **Open Status**: Indicates whether the location is currently open based on the current time and the location’s operating hours.
- **Expanded View**: A detailed view showing the operating hours for each day of the week, accessible by expanding the component.

## Imports

- `React`: Library for building user interfaces.
- `useState`: React Hook for managing component state.
- **Icons**: `Clock`, `ChevronDown`, `ChevronUp` from the `lucide-react` library.
- `LocationHoursBubble.css`: CSS file for styling the component.

## Component Structure

### State

- `isExpanded`: A boolean state to track whether the expanded view is visible or not.

### Props

- `location` (Object): The currently selected location object, which must include an `hours` property containing the operating hours for each day of the week.
- `theme` (string): Theme of the component, either `'dark'` or `'light'`.

## Render Logic

1. **Display Current Status**: Shows whether the location is currently "Open Now" or "Closed" based on the current day and time.
2. **Today’s Hours**: Displays the opening and closing hours for the current day if available.
3. **Expand/Collapse Toggle**: Allows users to expand the component to view the operating hours for all days of the week.
4. **Expanded View**: When expanded, displays the opening and closing hours for each day of the week, except the current day.

## Implementation Details

### `LocationHoursBubble` Component

#### Props

- **`location`**: The selected location, which must include an `hours` property structured as an object with each day of the week as a key. For example:
  ```json
  {
    "Monday": { "open": "09:00", "close": "18:00" },
    "Tuesday": { "open": "09:00", "close": "18:00" },
    ...
  }

- Made by: [Trey Ball](https://github.com/IIITreyIII)