# LocationList Component Documentation

## Overview

The `LocationList` component displays a list of bar locations, allowing users to search and select locations. It includes a search functionality with suggestions based on user input.

## Imports

- `React`: Library for building user interfaces.
- `useState`: React Hook for managing component state.
- `X`: An icon component from the `lucide-react` library.
- `locationList.css`: CSS file for styling the component.

## Functions

### `renderStars(starCount)`

This utility function generates star ratings based on the provided `starCount`.

#### Parameters

- `starCount` (number): The number of stars to display (out of 5).

#### Returns

- An array of JSX elements representing filled, half-filled, and empty stars.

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

### `SearchBar`

A sub-component used for searching locations.

#### Props

- `locations` (Array): An array of location objects used for generating search suggestions.

- `onSuggestionClick` (function): Callback function that is called when a suggestion is clicked.

#### State

- `searchQuery` (string): Holds the current text in the search bar.

- `suggestions` (Array): Holds filtered suggestions based on the search query.

#### Functions

- `handleSearch(event)`: Updates the search query and filters the locations based on user input. 

#### Returns

- A JSX element that includes:
  - An input field for entering search queries.
  - A dropdown list of suggestions that appears when there are matching locations.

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
```