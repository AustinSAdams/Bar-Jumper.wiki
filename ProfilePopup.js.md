# ProfilePopup.js

`ProfilePopup.js` manages the display of the user's profile information, friends list, and parties. The component provides functionality to view and remove friends, check friends' online statuses, and displays the user's profile details including name, age, gender, and contact information.

### Import Statements
- **React Imports**: `useState` and `useEffect` are imported from React to manage component state and side effects.
- **Firebase Imports**: Firestore functions (`getDoc`, `doc`, `onSnapshot`) are imported to retrieve user and friend data in real-time from Firestore.
- **User Context**: `useUser` is imported from the user context to access the currently signed-in user's data.
- **Custom Imports**: 
  - `removeFriend` is imported to allow for friend removal within the popup.
  - `UserCard` and `UserParties` components are imported for displaying friend details and user party data.
- **CSS Styles**: Imports `ProfilePopup.css` for styles specific to this component and `Friends.css` for styling related to the friends list.


#### Props
- **onClose** (Function): Callback function to close the popup when the close button is clicked.

#### Core Logic

1. **Fetching Friends**: `fetchFriends` retrieves friend data from Firestore for friends listed in the user's `friendsList`. The friends data is stored in the `friends` state.

2. **Fetching Friend Statuses**:  (`onSnapshot`) monitors each friend’s online status and update `friendsStatus` based on the friend’s Firestore data.

3. **Removing Friends**: `handleUnfriend` removes a friend from the list both locally and in the database.

4. **Calculating Age**: `calculateAge` uses the user's `birthday` to calculate and display their age.

#### UI Elements

- **Profile Details**: Displays user profile information including their photo, name, age, gender, email, and phone number.
- **Friends List**: Displays up to three friends initially, with an option to expand and view all friends. Friends are displayed using the `UserCard` component.
- **User Parties**: Integrates the `UserParties` component to show the user's party data within the popup.
- **Close Button**: Closes the profile popup when clicked.

#### Helper Functions
- **calculateAge**: Computes the user's age based on their `birthday`.

#### Return
Renders a container with the user's profile information, friends list, and party list. Includes a close button to exit the popup.

---

- Made by: [Trey Ball](https://github.com/IIITreyIII)
