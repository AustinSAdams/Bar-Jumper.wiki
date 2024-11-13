# Chat.js Documentation

## Overview
* Displays a list of chatrooms for each location that a user can click into.
* A user can send a message and have this message updated in real-time to firebase.
* Global, Private, and Group chatrooms available.

---

## Code Breakdown

### **Component Definition**
- `selectedChatroom`: Tracks the currently selected chatroom.
- `messages`: Holds the array of messages for the selected chatroom.
- `newMessage`: Stores the current input value for new messages.
- `privateChatrooms`: Used to set the current chatroom to a type: 'private'.
- `friends`: Allows the user's friends list to be pulled.
- `selectedFriends`: Lets the user choose who gets added to a group chat.

## **Handlers**
- `handleChatroomSelect`: Handles the selection of a chatroom, sets up the listener, and fetches the messages.
- `handleSendMessage`: Sends a new message to the selected chatroom and updates the message state.
- `handleCreateorSelectPrivateChatroom`: If a user already has a private chat with a friend then the user is directed there instead of creating multiple private chatrooms.
- `handleCreateGroupChatroom`: Used for creating a group chat.
- `handleFriendSelection`: Defines which friends are selected for a group chat.
- `handleDeleteChatroom`: Let's a user delete a specific chatroom.
- `onEnter`: Allows users to press the Enter Key when sending messages inside a chatroom.

## **Render (Return) Method**
- The component renders a list of chatrooms and displays the messages for that chatroom as well as the users associated with the respective chatroom.

## **Usage**
- To use the `Chat` component, import it into your desired file and pass the `chatrooms` and `chatroomId` as shown below:

```jsx
import Chat from './Chat';

<Chat chatrooms={chatroomList} chatroomId={currentChatroomId} />

