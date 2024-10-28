# Chat.js Documentation

## Overview
* Displays a list of chatrooms for each location that a user can click into.
* A user can send a message and have this message updated in real-time to firebase.

---

## Code Breakdown

### **Component Definition**
- `selectedChatroom`: Tracks the currently selected chatroom.
- `messages`: Holds the array of messages for the selected chatroom.
- `newMessage`: Stores the current input value for new messages.

## **Handlers**
- `handleChatroomSelect`: Handles the selection of a chatroom, sets up the listener, and fetches the messages.
- `handleSendMessage`: Sends a new message to the selected chatroom and updates the message state.

## **Render (Return) Method**
- The component renders a list of chatrooms and displays the messages for that chatroom.

## **Usage**
- To use the `Chat` component, import it into your desired file and pass the `chatrooms` and `chatroomId` as shown below:

```jsx
import Chat from './Chat';

<Chat chatrooms={chatroomList} chatroomId={currentChatroomId} />

