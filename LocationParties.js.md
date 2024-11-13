# LocationParties.js

`LocationParties.js` displays a list of scheduled parties for a specific location. When a location ID is provided, it fetches and renders all parties associated with that location using individual `PartyCard` components.

### Import Statements
- **React Imports**: `useState` and `useEffect` are imported from React to manage component state and handle side effects.
- **Firebase Imports**: Firestore functions (`collection`, `getDocs`) are imported to retrieve party data associated with the location from Firestore.
- **CSS Styles**: `LocationParties.css` contains styles specific to this component.
- **PartyCard Component**: Imports `PartyCard` to render individual party details.


#### Props
- **locationId** (String): The ID of the location used to filter and display relevant parties.

#### Logic

1. **Fetching Parties**: 
   - `fetchParties` retrieves party data from Firestore where each party's `locationId` matches the `locationId` prop provided to the component.
   - Populates the `parties` state with the list of filtered parties.

#### UI Elements

- **Parties List**: Displays each party in `parties` using the `PartyCard` component. If no parties are scheduled, it shows a placeholder message.

#### Return
Renders a container with a title "Scheduled Parties" and a list of `PartyCard` components for each party at the specified location.

---

- Made by: [Trey Ball](https://github.com/IIITreyIII)