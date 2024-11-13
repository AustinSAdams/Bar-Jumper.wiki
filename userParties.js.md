# UserParties.js

`UserParties.js` handels creation, display, and deletion of parties within the app. Users can create a new party, select a location, invite friends, and set arrival details. The component displays a list of the user's current parties and provides a form for party creation.

### Import Statements
- **React Imports**: `useState` and `useEffect` are imported from React to manage component state and side effects.
- **Firebase Imports**: Firestore functions (`collection`, `getDocs`, `getDoc`, `addDoc`) are imported to retrieve and update data in the Firestore database.
- **User Context**: `useUser` is imported from the user context to access the currently signed-in user's data.
- **PartyCard Component**: A child component, `PartyCard`, is used to display individual party details within the party list. These are displayed on the included users ['Profile Popup'](https://github.com/AustinSAdams/Bar-Jumper/wiki/ProfilePopup.js) and also shown on the locations ['LocationPopup'](https://github.com/AustinSAdams/Bar-Jumper/wiki/locationPopup.js).
- **CSS Styles**: `userParties.css` contains styles for this component.


#### Logic

1. **Fetching Locations**: Uses `fetchLocations` to retrieve location data from Firestore, populating the `locations` state with available locations for party creation.

2. **Loading Friends**: When a signed-in user has a friends list, `loadFriends` retrieves friend data from Firestore, populating the `friends` state with available friends to invite.

3. **Loading User's Parties**: `fetchParties` retrieves party data from Firestore, filtering for parties where the user is either the creator or an invited friend. Populates the `parties` state.

4. **Creating a Party**:
   - The `handleCreateParty` function opens an overlay with a form for party details.
   - The `handleConfirmParty` function submits the party form data to Firestore, adding a new party with users details (name, location, friends, arrival date, and time).

5. **Selecting Friends**: `toggleFriendSelection` toggles the selection of invited friends by updating the `selectedFriends` array.

6. **Deleting a Party**: `handleDeleteParty` removes a party from the `parties` list.

#### UI Elements

- **Party List**: Displays all parties in `parties` using `PartyCard` components.
- **Create Party Button**: Opens the overlay form for creating a new party.
- **Overlay Form**: Contains fields for party name, location, friends, arrival date, and time, along with Cancel and Confirm buttons.

#### Overlay Form Fields
- **Party Name**: A text input for naming the party.
- **Location**: A dropdown menu populated with `locations` data for selecting a party location.
- **Invite Friends**: A checkbox list populated with `friends` data for selecting invited friends.
- **Arrival Date**: A date input for specifying the party date.
- **Arrival Time**: A time input for specifying the party time.

#### Return
Renders a container with the title "My Parties," a list of `PartyCard` components, and the "Create Party" button. If the overlay is active, it displays the party creation form.

---

- Made by: [Trey Ball](https://github.com/IIITreyIII)