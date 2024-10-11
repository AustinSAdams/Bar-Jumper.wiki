# locationPopup.js Documentation


## Terminology

 **Portal**: A portal in React/Next.js is a feature that allows us to display content outside of the currently rendered component in the DOMs heirchary. This means we can display and interact with the content separate from its parent component, which in this case is the map component: `.app/map.js.`

- Portals rely on acessing the DOM, which is only available in the clients browser. This application is built on Next.js, which uses server sided rendering for pre-rendering all of the sites content. We need to ensure that portal-related code runs on the client side. To do this, we add **'use client'** to the parent components file (map.js). This tells Next.js that this component should only be rendered on the client side.


## Overview

`LocationDetails`  is a React component that displays information about stored locations on the map. It's designed to appear in the center of the screen as an overlay when a user selects a location on the map. Currently, it displays the location's name, address, open status, current and weekly operating hours, and distance from the user.


## Dependencies
- React
- react-dom (for Portal)
- @turf/turf (for distance calculation)

## Implementation Details

### Utility Functions

The `LocationDetails` component relies on several functions to handle calculating and displaying the data:

## `getOpenStatus(hours, currentDay, currentTime)`

Determines if a location is currently open or closed based on the current weekday and time compared to the locations hours. 

- **Parameters:**
  - `hours`: Object containing operating hours for each day (sourced from 'hours' field in locations document, inside firebase DB,)
  - `currentDay`: String representing the current week day (ex. "Monday")
  - `currentTime`: String representing the current time in 24-hour format

- **Returns:** "Open" or "Closed"

## `formatTime(time)`

Since the locations operating hours are stores in 24HR format for logic, we need to format the times to 12HR format for display to users. This is the purpose of this function.

- **Parameters:**
  - `time`: String in 24-hour format (ex. "14:30")

**Logic**
- The `time` parameter recives time data as string in 24HR format. We split the string at the ":" into two parts, **hours** and **minutes**.

- `parseInt()` is used on the **hours** string to convert it to an integer. We only do this to hours, since minutes do not need conversion to 12HR format.

- The ternary operation ``` hour >= 12 ? 'PM' : 'AM' ``` checks whether the hour int is 12 or more. If so, it sets the ampm variable to "PM"; otherwise, "AM".

- ```hour % 12```  uses modulo to convert the hour from 24 to 12-hour format. Example: 14 % 12 = 2. So, 14:00 = 2:00 PM

**Returns:** Formatted time string (ex. "2:30 PM")


## `updateDayOrder(today)`

Reorders the weekdays to start at the current day in the expanded view of a locations buisness hours.
The function uses a `"WEEKDAYS"` array with all the weekdays as strings.

- **Parameters:**
  - `today`: String representing the current day

**Logic**
- `WEEKDAYS.indexOf(today)` finds the index of the current day in the WEEKDAYS array.

- `WEEKDAYS.slice(todayIndex)` returns all days from current day to the end of the week.

- `WEEKDAYS.slice(0, todayIndex)` gets all days from the start of the week up to day before current.

- These two slices are combined using the spread operator `[...slice1, ...slice2]`

 **Returns:** Formated array of weekdays, starting from the current day

## `calculateDistance(userLocation, locationCoords)`

Calculates the distance between the user's location and a specific bars location using the Turf.js library for geospatial measuring.

- **Parameters:**
  - `userLocation`: Object containing user's coordinates `[longitude, latitude]`
  - `locationCoords`: Object containing location's coordinates `[longitude, latitude]`
  
 
**Logic**
  - Checks if all necessary coordinate data is available. If not, it returns `null`.

- Then we create two Turf.js point objects:
  - `from`: the user's location
  - `to`: the bar's location
- The `turf.distance()` function calculates the distance between these points:
  - The `{units: 'miles'}` option specifies that the distance should be in miles.
  - `.toFixed(1)` rounds the result to one decimal place.


 **Returns:** Distance in miles as a string, or null if coordinates are missing.

## Component Structure

#### State
- `showWeeklyHours`: Boolean to toggle the display of weekly hours
- `portalRoot`: Reference to the DOM node where the portal will be rendered

#### Props
- `location`: Object containing location details
- `onClose`: Function to close the popup
- `userLocation`: Object containing user's current location


## Popup Render Logic 
- `(const LocationDetails = ({ location, onClose, userLocation }) => {)`

- The component uses the `useEffect` hook to set the portals root to the document body on component mount.


1.  If `location` or `portalRoot` is not available, the component returns `null`, the component will not render.

2. The component calculates the current day and time using the `Date` object.

3. Locations hours are formatted using the `formatTime` function, displaying in 12-hour format for user.

4. The `getOpenStatus` function calculates whether the location is currently open or closed.

5. The `updateDayOrder` function reorders the days of the week, starting with the current day.

6. If user location is available, the distance to the location is calculated using the `calculateDistance` function. If the user location was turned on, but then turned off, calculate distance will reference the users last pingged location.

7. The component uses `createPortal` to render the content at the `portalRoot`, which is set to `document.body`. This is what allows the component to appear on top of other content like the map.

9. The `dismissPopup` function closes the popup if the user clicks outside the popup window.
   - The weekly bar hours are toggleable, open or closed.
   - The close button triggers the `onClose` prop function to close the popup.

## Implementation

This is designed to be used with a Mapbox **map** component, using a Mapbox **Marker** for location icon points. When a user selects a location on the map, this is the baseline jsx is needed to render the component.

```jsx
<LocationDetails
  location={selectedLocation}
  onClose={handleClosePopup}
  userLocation={userCurrentLocation}
/>
```

## Future Implementaions

1. Evolve component be a hub that centralizes core app features to indiviual locations, such as location chats, user count, etc.
2. Connect to users in database, to allow for implementaion of other app features, pictures, etc.
3. Add more location infomration options, like menu, popular times, etc.
4. Add animations between transitions through the popup and open/close.
5. Rework UI layout and design to propely display new content and features.

Trey Ball -- 10/11/24 -- Sprint 1 --

