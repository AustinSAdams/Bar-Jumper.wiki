# map.js Documentation

## Terminology

**[Mapbox GL JS:](https://docs.mapbox.com/mapbox-gl-js/guides/)** A JavaScript library that uses WebGL to render interactive maps from vector tiles and Mapbox styles. It's a core feature of this application, and their documentaion is quite extensive with plenty of examples.

**[GeolocateControl:](https://docs.mapbox.com/mapbox-gl-js/example/locate-user/)** A user interface component provided by Mapbox GL JS that allows users to locate themselves on the map. It can be used to find and track the user's location, as well as to move the map view to the user's current position.

**[Marker:](https://docs.mapbox.com/mapbox-gl-js/api/markers/)** A visual element placed at specific geographic coordinates on the map. In our case, we're using markers to represent bar locations. 

**[NavigationControl:](https://docs.mapbox.com/mapbox-gl-js/example/navigation/)** A user interface component that provides zoom and rotation controls for the map. It allows users to zoom in and out, as well as reset the map's pitch and bearing to their default values.

## Overview

`BarMap` is a React component that renders an interactive map displaying bar locations. The map uses Mapbox GL JS for map rendering and includes features like custom map styles, geolocation, and location popups. The mapbox studio website is used to create map styles, and where a style ID can be obtained. A mapbox API key is also required.

## Dependencies
- React
- react-map-gl (Mapbox GL wrapper for React)
- LocationDetails  (popup component from `'./locationPopup'` )

## Implementation Details

### State Management

The component uses several state variables to manage the map's behavior:

- `viewport`: Controls the current view of he map (longitude, latitude, zoom, pitch, bearing).
- `mapStyle`: current loaded map style URL.
- `selectedLocation`: Stores the currently selected bar location.
- `userLocation`: Keeps track of the user's current position.

### Refs

- `mapRef`: References the Mapbox GL map instance.
- `geolocateControlRef`: References the GeolocateControl component for user location tracking.

### Functions

## `onGeolocate(e)`

Callback fired when the user's location is obtained.

- **Parameters:**
  - `e`: Geolocation event object containing coordinates.

**Logic**
- Extracts longitude and latitude from the event.
- Updates `userLocation` state.
- Uses `mapRef` to fly the map view to the target location.

## `openLocationPopup(location)`

Triggers the display of location details when a marker is clicked.

- **Parameters:**
  - `location`: Object containing details of the selected bar

**Logic**
- Sets `selectedLocation` state to the clicked location, which renders the `LocationDetails` component.

## `closeLocationPopup()`

Closes the location details popup.

**Logic**
- Resets the `selectedLocation` state to `null`, closing the `LocationDetails` component.

## Component Structure

The `BarMap` component renders a `Map` component using react-map-gl wrapping libarary. This allows for better compatibility between React and Mapbox. Inside BarMap:

1. `NavigationControl`: Provides zoom and rotation controls.
2. `GeolocateControl`: Allows users to find and track their location on the map.
3. `Marker` components: Represent each bar location on the map.

Outside the `Map`, we have:
- Buttons for switching map styles in the top right.
- `LocationDetails` component for displaying bar information.

## Render Logic

1. The component initializes with a default viewport centered on a specific location with `setViewport`.

2. Map style inits with a dark theme but can be toggled to a light theme.

3. Markers are rendered for each location in the `locations` prop, displaying a beer emoji and the bar's name.

4. When a marker is clicked, it calls `openLocationPopup` with the instanced location data.

5. The `GeolocateControl` allows users to provide their location. When activated, it updates `userLocation` and moves the map view to their location.

6. The `LocationDetails` component is always rendered, but is only visible when `selectedLocation` is not null.

## Implementation

To use this component, you need to pass it an array of location objects:

```jsx
<BarMap locations={barLocations} />
```

Each location object should have properties like `id`, `name`, `longitude`, `latitude`, `hours: open & close`, `address`

## Future Implementations

1. Customize marker icons to be more descriptive of the location they represent.
3. Be able to see how many users are at a specific location on the map.
4. Implement a "directions" link to google/apple maps
5. Add a filter system to show only bars meeting certain criteria (e.g., open now, type of bar).

- Made by: [Trey Ball](https://github.com/IIITreyIII) -- 10/11/24 -- Sprint 1 --
