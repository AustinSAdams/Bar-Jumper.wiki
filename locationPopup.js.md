# locationPopup.js Documentation

## Terminology

- **Portal**: A React/Next.js feature that allows displaying content outside the currently rendered component's DOM hierarchy. This is essential for popups that need to overlay other content. In this case, the portal's root is set to the document body in `map.js` for rendering.

## Overview

`LocationDetails` is a React component that displays detailed information about a location on the map. It is designed to appear as an overlay when the user selects a location. This component supports the following features:
- Displays the location’s name, address, phone number, open status, current and weekly hours, distance from the user, and star rating.
- Includes various interactive action buttons like favorites, directions, chat, and menu.
- Implements a collapsible view that shows additional information, including hours of operation, image gallery, and reviews when expanded.
- Supports switching between a list view of all locations and a detailed view for a specific location.

## Dependencies

- **React**
- **react-dom (for Portal)**
- **@turf/turf (for distance calculation)**
- **Mapbox Directions API (for travel mode and route calculation)**
- **Lucide Icons (for UI icons)**
- **FavoriteButton**: Component for favoriting locations
- **LocationHoursBubble**: Component to display operating hours
- **LocationList**: Component for list view of all locations
- **LocationReviews**: Component to display reviews and ratings
- **LocationImageGallery**: Component for displaying an image gallery
- **getOpenStatus**: Utility function to determine the open status
- **renderStars**: Utility function to render star ratings, from locationList.js

## Implementation Details

### Utility Functions

### `calculateDistance(userLocation, locationCoords)`

Calculates the distance between the user's location and a specific location's coordinates using the Turf.js library.

- **Parameters**:
  - `userLocation`: Object containing user's coordinates `{longitude, latitude}`
  - `locationCoords`: Object containing location's coordinates `{longitude, latitude}`
- **Returns**: Distance in miles as a string (to one decimal place) or `null` if coordinates are missing.

**Logic**:
- Creates two Turf.js point objects for the user and selected location.
- Uses `turf.distance` to calculate the distance in miles.
- Rounds the result to one decimal place using `.toFixed(1)`.

### `getTravelTimeAndMode(userLocation, locationCoords)`

Fetches travel time and mode using the Mapbox Directions API based on the user's distance from the selected location.

- **Parameters**:
  - `userLocation`: Object with user's coordinates `{longitude, latitude}`
  - `locationCoords`: Object with location coordinates `{longitude, latitude}`
- **Returns**: An object containing travel time (in minutes), travel mode, and route geometry, or an error message if the fetch fails.

**Logic**:
- Determines the travel mode (either walking or driving) based on the calculated distance.
- Sends a request to the Mapbox Directions API using the chosen travel mode and user/location coordinates.
- Parses the response to extract travel time and route geometry.

### Component Structure

#### State
- `portalRoot`: Reference to the DOM node where the portal will be rendered.
- `travelTime`: Time required to reach the location, based on the user's current location.
- `travelMode`: Mode of travel (walking or driving).
- `directionsRoute`: Route geometry fetched from Mapbox Directions API.
- `selectedImage`: For future image preview functionality.
- `isExpanded`: Boolean to track if the popup is expanded or collapsed.

#### Properties
- `locations`: Array of location objects to display in list view.
- `location`: Object containing details of the currently selected location.
- `onClose`: Function to close the popup.
- `userLocation`: Object containing user's current location.
- `theme`: Indicates the current theme (dark or light).
- `onGetDirections`: Function to handle directions request.
- `isOpen`: Boolean indicating whether the popup is open.
- `onSelectLocation`: Function to select a location from the list.
- `view`: Current view mode (either 'list' or 'popup').
- `onChangeView`: Function to switch between views.

## Popup Render Logic

1. **Setup Portal**: The component uses `useEffect` to set the portal’s root to the document body, allowing the popup to overlay the map.
2. **Fetch Travel Time and Route**: If the user’s location and a selected location are provided, `getTravelTimeAndMode` is called to calculate travel time, mode, and route.
3. **Toggle Expand**: Allows toggling between expanded and collapsed states.
4. **Dismiss Popup**: Implements logic to close the popup if the user clicks outside the popup window (currently not functional).
5. **Handle Directions**: Triggers the `onGetDirections` function if a valid route is available.

### Render Content

The content rendered inside the popup varies based on the `view` prop:
- **List View**: Renders the `LocationList` component, allowing users to browse all locations.
- **Popup View**: Displays detailed information about the selected location, including:
  - **Header**: Contains a back arrow, profile image (if available), location details (name, status, distance), address, and phone number. Displays a close button to exit the popup.
  - **Action Buttons**: Includes:
    - **Favorite Button**: Allows users to favorite the location.
    - **Travel Info**: Shows travel time and mode with an icon (footprints for walking, car for driving) and a button for directions.
    - **Chat Bubble**: Placeholder button for future chat functionality.
    - **Menu Bubble**: Opens a location's menu link (if provided) in a new tab.
  - **Expanded Content**: Displays additional sections when the popup is expanded:
    - **Location Hours**: Displays operating hours using `LocationHoursBubble`.
    - **Image Gallery**: Displays a collection of images using `LocationImageGallery`.
    - **Reviews Section**: Shows user reviews using `LocationReviews`.

### Future Implementations

1. **Centralized Features**: Centralize features like location chats, user count, and more in this component.
2. **Additional Location Information**: Include more details like popular times, menus, and events.
3. **Improved Transitions**: Add smooth animations for transitioning between popup states.
4. **UI Redesign**: Update the UI to accommodate new features and better present information.

- Made by: [Trey Ball](https://github.com/IIITreyIII)