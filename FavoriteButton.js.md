# FavoriteButton Component Documentation

## Overview

The `FavoriteButton` component allows users to favorite or unfavorite a specific location. It displays the current count of favorites for a location and indicates whether the location is favorited by the current user. The component uses Firebase to fetch and update the favorite status of locations and users. It also handels updating the locations starCount to accuratley display ratings.

## Terminology

- **Favorite**: A mark indicating that a user has selected a location as a favorite. This is tracked in both the location's document and the user's document in Firebase.
- **User Favorites**: A collection in Firebase that stores an array of favorited location IDs for each user.

## Imports

- `useState`, `useEffect`: React Hooks for managing state and side effects.
- **Firebase Firestore Functions**: `doc`, `getDoc`, `updateDoc`, `setDoc` from Firebase Firestore for interacting with the database.
- `db`: The configured Firebase Firestore instance.
- `Heart`: An icon component from the `lucide-react` library representing the favorite button.
- `useUser`: Custom hook to retrieve the current user context.
- `FavoriteButton.css`: CSS file for styling the component.

## Component Structure

### States

- `locationData`: An object containing the count of favorites and whether the current user has favorited the location. The initial state is `{ count: 0, isFavorited: false }`.
- `isLoading`: A boolean to track if the favorite button is processing an update, preventing multiple rapid clicks.

### Properties

- `locationId` (string): The ID of the location being favorited or unfavorited.

### User Context

The component relies on the `useUser` hook to retrieve information about the currently signed-in user.

## Render Logic

1. **Display Favorite Count**: The button shows the current number of favorites for the location.
2. **Indicate Favorited Status**: The button visually indicates if the current user has already favorited the location by applying the `favorited` class.
3. **Handle Click Event**: Clicking the button toggles the favorite status and updates the count in Firebase.

## Implementation Details

### `FavoriteButton` Component

#### Properties

- **`locationId`**: The unique ID of the location.

#### States

- **`locationData`**: Tracks the count of favorites and whether the location is favorited by the current user.
- **`isLoading`**: A boolean that indicates whether the component is currently processing a favorite or unfavorite action.

### Functions

#### `fetchLocationData`

An asyn function to fetch the favorite count and user's favorited status for the current location.

**Logic**:
- Retrieves the location document from Firebase using the `locationId`.
- Retrieves the user's favorites document (if the user is signed in) to check if the location is favorited.
- Updates the component state with the count and favorited status.

#### `handleFavorite`

An asyn function to toggle the favorite status of the current location.

**Logic**:
- Checks if a user is signed in. If not, it alerts the user to sign in.
- If the location is not favorited:
  - Increases the favorite count for the location in Firebase.
  - Adds the location ID to the user's favorites array in Firebase.
- If the location is already favorited:
  - Decreases the favorite count for the location in Firebase.
  - Removes the location ID from the user's favorites array in Firebase.
- Updates the component state to reflect the new count and favorited status.

### `useEffect`

The `useEffect` hook is used to fetch the initial favorite data whenever the `locationId` or `user` changes.

## CSS Classes

- `.favorite-button`: Base styling for the favorite button.
- `.favorited`: Styling applied when the location is favorited by the current user.

## Usage Example

```jsx
import FavoriteButton from './FavoriteButton';

const App = () => {
  return (
    <FavoriteButton locationId="123" />
  );
};
```
- Made by: [Trey Ball](https://github.com/IIITreyIII)