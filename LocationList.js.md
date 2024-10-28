# LocationList Component Documentation

## Overview

The `LocationList` component displays a list view of bar locations, allowing users to search for and select locations. It includes a search functionality with suggestions based on user input. When a location is selected, detailed information about that location is displayed in the `LocationDetails` component. The list view is accessible when the `LocationDetails` component is in 'list' view mode.

## Terminology

- **Search Bar**: A UI component that allows users to search through available locations. It filters suggestions based on the user’s input and displays them in a dropdown list.
- **List View**: A feature in the `LocationDetails` component that displays a list of all locations when the user switches to this view.

## Imports

- `React`: Library for building user interfaces.
- `useState`: React Hook for managing component state.
- `X`: An icon component from the `lucide-react` library.
- `locationList.css`: CSS file for styling the component.

## Dependencies

- **React**
- **Lucide Icons (for UI icons)**
- **renderStars**: Utility function to render star ratings
- **SearchBar**: Component for handling the location search functionality

## Activation and Structure

The `LocationList` component is conditionally rendered based on the `view` property in `LocationDetails`. If the `view` is set to 'list', the component renders the list of locations instead of detailed information for a specific location.

## Functions

### `renderStars(starCount)`

This utility function generates star ratings based on the provided `starCount`.

#### Parameters

- `starCount` (number): The number of stars to display (out of 5).

#### Returns

- An array of JSX elements representing filled, half-filled, and empty stars.

**Logic**:
- Creates an array of five elements, representing five stars.
- Compares each star’s position with the `starCount` to determine if it should be a full, half, or empty star.
- Returns a filled star if the star’s index is less than `starCount`, a half-filled star if it is partially full, or an empty star otherwise.

## Component Structure

### `LocationList`

The main component that displays the list of locations.

#### Props

- `locations` (Array): An array of location objects. Each object must include:
  - `id` (string): Unique identifier for the location.
  - `name` (string): Name of the location.
  - `address` (string): Address of the location.
  - `starCount` (number): Rating of the location.

- `onSelectLocation` (function): Callback function that is called when a location is selected.

- `onClose` (function): Callback function that is called when the close button is clicked.

- `theme` (string): Theme of the component, either `'dark'` or `'light'`.

#### Returns

- A JSX element representing the location list, which includes:
  - A header with the title and a search bar.
  - A list of locations with ratings.

## List Render Logic

1. **Header**: Displays the title 'Bar Locations' with a search bar and close button. The close button triggers the `onClose` prop function.
2. **SearchBar**: Filters the list of locations based on the user's input. Displays a dropdown list of filtered suggestions.
3. **Location List**: Renders a list of location items based on the `locations` prop. Each item displays:
   - **Name**: The location’s name.
   - **Address**: The location’s address.
   - **Star Rating**: The location’s star rating, rendered using the `renderStars` function.

### `SearchBar` Component

#### States

- `searchQuery`: The current text input in the search bar.
- `suggestions`: A filtered list of location suggestions based on the search query.

#### Properties

- `locations`: Array of location objects to filter through.
- `onSuggestionClick`: Function to handle selecting a suggestion from the dropdown list.

### Search Bar Logic

1. **Search Input**: Accepts user input and updates the `searchQuery` state.
2. **Filter Locations**: Filters the `locations` prop based on the user's search query. Only includes locations whose names contain the search query.
3. **Display Suggestions**: Displays the filtered locations as a dropdown list. Clicking on a suggestion triggers the `onSuggestionClick` prop function.

## CSS Classes

- `.location-popup-content`: Base styling for the location list popup.
- `.dark-mode`: Styling applied when the theme is dark.
- `.location-popup-header`: Styling for the header section.
- `.location-popup-title`: Title styling.
- `.location-list`: Container for the list of locations.
- `.location-list-item`: Individual location item styling.
- `.location-rating`: Container for the star ratings.
- `.star`: Base class for stars; includes `filled` and `half` variants.
- `.relative`, `.absolute`, `.list-none`, `.rounded-[10px]`: Utility classes for layout and styling.

## Usage Example

```jsx
import LocationList from './LocationList';

const locations = [
  { id: '1', name: 'Bar One', address: '123 Main St', starCount: 4 },
  { id: '2', name: 'Bar Two', address: '456 Oak Ave', starCount: 3.5 },
];

const App = () => {
  const handleSelectLocation = (location) => {
    console.log('Selected location:', location);
  };

  const handleClose = () => {
    console.log('Closed the location list');
  };

  return (
    <LocationList 
      locations={locations} 
      onSelectLocation={handleSelectLocation} 
      onClose={handleClose} 
      theme="light" 
    />
  );
};
