# LocationReviews Component Documentation

## Overview

The `LocationReviews` component displays a list of reviews for a specific location and allows users to add their own reviews if they are signed in. Users can rate locations with a star rating and write a text review. The component integrates with Firebase to store and retrieve reviews for each location, and is currently used inside of LocationPopup to display reviews for a selected location.

## Terminology

- **Review**: A text and star rating provided by users for a specific location.
- **User Context**: Refers to the current signed-in user retrieved using `useUser()` from the context.

## Imports

- `React`: Library for building user interfaces.
- `useState`, `useEffect`: React Hooks for managing state and side effects.
- `useUser`: Custom hook to retrieve the current user context.
- `locationReviews.css`: CSS file for styling the component.
- **Firebase Firestore Functions**: `collection`, `doc`, `getDocs`, `orderBy`, `query`, `addDoc`, `updateDoc` from Firebase Firestore for interacting with the database.
- `renderStars`: Utility function from `locationList` to render star ratings.

## Functions

### `LocationReviews`

The main component that displays and manages reviews for a location.

#### Properties

- `location` (Object): The currently selected location object, containing its `id` and other relevant details.
- `theme` (string): Theme of the component, either `'dark'` or `'light'`.

#### States

- `reviews` (Array): Holds the list of fetched reviews for the current location.
- `newReview` (string): Holds the text of the new review being written.
- `starRating` (number): Holds the star rating for the new review.

#### Returns

- A JSX element representing the list of reviews, a form to add new reviews, and an input to rate the location with stars.

## Component Structure

### State

- `reviews`: An array containing the list of reviews fetched from the Firestore database.
- `newReview`: A string holding the text of the review being added.
- `starRating`: A number representing the rating given by the user (1 to 5).

### Propertiess

- `location`: The currently selected location object.
- `theme`: Determines whether the component uses `'dark'` or `'light'` styling.

## Render Logic

1. **Fetch Reviews**: The component fetches the list of reviews from Firestore using `useEffect` when the component mounts or when the location changes. The reviews are sorted by timestamp.
2. **Display Reviews**: Each review is displayed with the username, timestamp, text content, and star rating using the `renderStars` function.
3. **Add Review Section**: A text area and star rating input allow users to write and rate a new review if they are signed in. The user must provide both a text review and a star rating to submit.
4. **Add Review Button**: Submits the new review to Firestore if the user is signed in and the required fields are filled.

## Firebase Integration

The component interacts with Firebase Firestore to store and retrieve reviews. It performs the following actions:

- **Fetch Reviews**: Retrieves the reviews for the current location by querying Firestore using the location's `id` and sorting them by `timestamp`.
- **Add Review**: Adds a new review document to the Firestore collection, including the `userId`, `username`, `text`, `starRating`, and `timestamp`. It also updates the average star rating for the location.

## Utility Functions

### `renderStars(starCount)`

Generates a visual star rating based on the number of stars provided.

#### Parameters

- `starCount`: Number of stars to render (1 to 5, can be fractional).

#### Returns

- An array of star elements representing the rating.

**Logic**:
- Creates an array of five elements representing five stars.
- Compares each star’s position with the `starCount` to determine if it should be a full, half, or empty star.

### `handleAddReview`

Handles the addition of a new review to the database.

#### Logic

- Checks if the user is signed in. If not, it alerts the user to sign in first.
- Checks if the review contains text and a star rating. If not, it alerts the user.
- Constructs a review object containing the `userId`, `username`, `text`, `starRating`, and a server-generated timestamp.
- Adds the review to Firestore and updates the state to include the new review.
- Calculates the new average star rating for the location and updates Firestore.

### `handleStarClick`

Handles clicking on a star to set the star rating for the new review.

#### Logic

- Sets the `starRating` state based on the star that was clicked.

## CSS Classes

- `.location-reviews`: Base styling for the review section.
- `.dark-mode`: Styling applied when the theme is dark.
- `.review`: Styling for individual reviews.
- `.review-header`: Styling for the header section of each review, containing the username and timestamp.
- `.review-username`: Styling for the review author’s username.
- `.review-timestamp`: Styling for the review timestamp.
- `.review-text`: Styling for the text of the review.
- `.review-stars`: Styling for the star rating of each review.
- `.add-review`: Styling for the section where users can add a new review.
- `.star`: Base class for stars in the review input; includes the `filled` variant for selected stars.
- `.star-rating-input`: Container for the star rating input.

## Usage Example

```jsx
import LocationReviews from './LocationReviews';

const location = { id: '123', name: 'Bar One' };

const App = () => {
  return (
    <LocationReviews 
      location={location} 
      theme="light" 
    />
  );
};
