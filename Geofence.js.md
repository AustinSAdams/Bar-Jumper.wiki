
# Geofence.js

`Geofence.js` handles the tracking user location and geofencing for locations within the app. When a users location is within a certain distance  of a location, the user is considered to be at the location. This updates the locations userCount and shows relevant information about that user, if they prefer to share it.

### Import Statements
- **React Imports**: `useEffect` is imported from React to handle side effects.
- **Firebase Imports**: Various Firestore functions (`doc`, `updateDoc`, `arrayUnion`, `arrayRemove`) are imported to interact with the Firestore database.
- **User Context**: `useUser` is imported from the user context to access the currently signed-in user's data.
- **Geospatial Library**: `@turf/turf` is used for geospatial calculations to determine the user's proximity to locations.


#### Props
- **locations** (Array): An array of location objects, where each object contains the data needed to determine if the user is within the geofence.

#### Core Logic

1. **User Authentication Check**: If no signed in user is found, the geofence does not count them.

2. **Location Update**: 
   - The `updateLocation` function is triggered whenever the user's position changes. It:
     - Acquires the user's coordinates.
     - Checks each location in `locations` to see if the user is within the geofence.
     - Updates the `currentUsers` field in each location document in Firestore by adding or removing the user's `uid`.


3. **Geolocation Watcher**:
   - Sets up a watcher to monitor changes in the user's position using `navigator.geolocation.watchPosition`.
   - This constantly keeps the users location in reference, and allows for comparison againt the users `distance <= geofenceRadius;`

4. **Cleanup**: 
   - The `removeUserFromLocations` function is triggered upon page unload or logout to ensure that the user's `uid` is removed from all location records.
   - We also needed to create a  `beforeunload` to call `removeUserFromLocations` on page exit, to ensure that the user is removed from all locations when they leave the page or logout.

#### Helper Function: isWithinGeofence
The `isWithinGeofence` function determines if the user is within a defined radius (45.72 meters, approximately 150 feet) of a given location.

- **Inputs**:
  - `userLocation`: An object with the user's current longitude and latitude.
  - `location`: An object with the target location's longitude and latitude.
- **Output**: Returns `true` if the user is within the geofence radius, `false` otherwise.

#### Return
The component does not render any UI and returns `null`.

---
- Made by: [Trey Ball](https://github.com/IIITreyIII)