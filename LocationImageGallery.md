# LocationImageGallery Component Documentation

## Overview

The `LocationImageGallery` component allows users to view and upload images for a specific location. It includes a horizontally scrollable image gallery, and authenticated users can upload their own images. The component interacts with Firebase to upload and retrieve images.

## Terminology

- **Scroll Position**: Tracks the current horizontal scroll in the image gallery.
- **Image Upload**: Allows authenticated users to upload images to Firebase, which are then displayed in the gallery.

## Imports

- `React`: Library for building user interfaces.
- `useState`, `useRef`: React Hooks for managing state and references.
- **Icons**: `Plus`, `ChevronLeft`, `ChevronRight` from the `lucide-react` library.
- **Firebase Storage Functions**: `ref`, `uploadBytes`, `getDownloadURL` for storing and retrieving images.
- **Firebase Firestore Functions**: `doc`, `updateDoc`, `arrayUnion` for updating the location's document with uploaded images.
- `useUser`: Custom hook to retrieve the current user context.
- `locationImageGallery.css`: CSS file for styling the component.

## Component Structure

### State

- `scrollPosition`: Holds the current scroll offset for the image gallery.
- `isUploading`: A boolean to track if an image is currently being uploaded.

### Properties

- `location` (Object): The currently selected location object, which includes an `uploadedImages` property containing an array of image data.
- `theme` (string): Theme of the component, either `'dark'` or `'light'`.

### User Context

The component relies on the `useUser` hook to retrieve information about the currently signed-in user, including their `uid` and `displayName`.

## Render Logic

1. **Image Gallery Display**: Shows the uploaded images for the location in a horizontally scrollable gallery.
2. **Navigation Buttons**: Allows users to scroll left or right through the image gallery using navigation buttons.
3. **Image Upload Button**: Displays an upload button for authenticated users, allowing them to upload images.
4. **Image Attribution**: Displays the username of the user who uploaded each image.

## Implementation Details

### `LocationImageGallery` Component

#### Properties

- **`location`**: The currently selected location, which must include an `uploadedImages` property structured as an array of objects. Each object should contain:
  - `url` (string): The URL of the uploaded image.
  - `userId` (string): The ID of the user who uploaded the image.
  - `username` (string): The display name of the user who uploaded the image.
  - `timestamp` (number): The timestamp of when the image was uploaded.

- **`theme`**: A string that determines the component's theme (`'dark'` or `'light'`).

#### States

- **`scrollPosition`**: Tracks the horizontal scroll offset for the image gallery.
- **`isUploading`**: A boolean that indicates whether an image is being uploaded.

### Helper Functions

#### `handleScroll`

Handles scrolling within the image gallery.

**Parameters**:
- `direction` (string): The direction of the scroll, either `'left'` or `'right'`.

**Logic**:
- Updates the `scrollPosition` state based on the direction.
- Scrolls the gallery container smoothly to the new position.

#### `handleImageUpload`

Handles the image upload process for authenticated users.

**Logic**:
- Checks if the user is signed in. If not, alerts the user to sign in first.
- Validates the selected file to ensure it is of an allowed type (`jpeg`, `png`, or `webp`).
- Creates a unique filename and uploads the image to Firebase Storage.
- Retrieves the download URL for the uploaded image.
- Updates the location's document in Firebase Firestore with the new image data, including the URL, `userId`, `username`, and a timestamp.
- Resets the file input and upload state upon successful upload.

### `useEffect`

No `useEffect` is used in this component since the images are passed in through props.

## CSS Classes

- `.location-image-gallery`: Base styling for the image gallery container.
- `.dark-mode`: Styling applied when the theme is dark.
- `.gallery-container`: Container for the entire gallery, including images and navigation buttons.
- `.nav-button`: Styling for the left and right navigation buttons.
- `.images-container`: Container for holding the uploaded images and the upload button.
- `.image-wrapper`: Styling for each image wrapper, including the image and attribution text.
- `.gallery-image`: Styling for individual images in the gallery.
- `.image-credit`: Styling for the attribution text that displays the username of the uploader.
- `.upload-wrapper`: Container for the upload button and input element.
- `.upload-button`: Styling for the upload button, including a loading state when an image is being uploaded.
- `.hidden-input`: Styling for hiding the file input element.

## Usage Example

```jsx
import LocationImageGallery from './LocationImageGallery';

const location = {
  id: '123',
  uploadedImages: [
    {
      url: 'https://example.com/image1.jpg',
      userId: 'user1',
      username: 'JohnDoe',
      timestamp: 1634567890000,
    },
    {
      url: 'https://example.com/image2.jpg',
      userId: 'user2',
      username: 'JaneDoe',
      timestamp: 1634567900000,
    },
  ],
};

const App = () => {
  return (
    <LocationImageGallery 
      location={location} 
      theme="light" 
    />
  );
};
