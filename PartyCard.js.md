# PartyCard.js

`PartyCard.js` is responsible for displaying individual party details within a card style format. Each card includes the party name, location, arrival time, and a list of invited friends. Additionally, users can delete the party using a delete button on each card.

### Import Statements
- **React Imports**: `useState` and `useEffect` are imported from React to manage state and handle side effects for the component.
- **Firebase Imports**: Firestore functions (`doc`, `getDoc`, `deleteDoc`) are imported to retrieve and delete party and location data from Firestore.
- **CSS Styles**: `PartyCard.css` contains styles for this component.
- **Icons**: `Trash2` icon from `lucide-react` is used for the delete button.


#### Props
- **party** (Object): Contains the data for the party, including party name, location ID, friends list, and arrival details.
- **onDelete** (Function): Callback function that triggers the removal of the party card from the displayed list when the party is deleted.

#### Logic

1. **Fetching Location Data**: 
   - `fetchLocationData` retrieves the location's image and name from Firestore based on the `locationId` in the party data.
   - The location image defaults to a placeholder if not available.

2. **Fetching Usernames**: 
   - `fetchUsernames` retrieves usernames for friends invited to the party from Firestore using their user IDs. If a friend's username is unavailable, it defaults to "Unknown User."

3. **Deleting Party**: 
   - `handleDelete` removes the party from Firestore and calls `onDelete` to update the parent component's party list.

#### UI Elements

- **Party Card Image**: Displays the image of the party location or a default image if no specific image is provided.
- **Party Details**: Includes the party name, location name, arrival date, and time.
- **Friends List**: Renders the list of usernames of friends invited to the party.
- **Delete Button**: An icon button to delete the party, shown as a red `Trash2` icon.

#### Return
Renders a card with the party's image, name, location, arrival details, friends list, and a delete button.

---

- Made by: [Trey Ball](https://github.com/IIITreyIII)