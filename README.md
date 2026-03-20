 Real-Time Collaborative Editor:

  A web-based application that allows multiple users to edit a document simultaneously in real-time.

 Overview:

This project demonstrates how real-time collaboration works using WebSocket technology. When one user types, the changes are instantly reflected to all connected users.

 Key Features:

✔️ Real-time text editing
✔️ Multi-user collaboration
✔️ Instant synchronization
✔️ Simple and responsive UI


 Tech Stack:

| Layer     | Technology           |
| --------- | -------------------- |
| Frontend  | React.js ⚛️          |
| Backend   | Node.js + Express 🚀 |
| Real-time | Socket.IO 🔌         |


 Architecture:

```id="arch1"
User A  →  
          Server (Socket.IO) → Broadcast → User B  
User B  →

 Installation Guide:

Step 1: Clone Project

```id="clone1"
git clone <https://github.com/Kkirythika/Real-collabrative-editor.git>
cd project-folder

Step 2: Start Backend

```id="backend1"
cd server
npm install
node server.js
```

Step 3: Start Frontend

```id="frontend1"
cd client
npm install
npm start

 How It Works:

1. Open the application in browser 🌐
2. Open multiple tabs
3. Start typing 
4. Watch real-time updates 

 Output Preview:

*Live editing across multiple users
*Instant synchronization

Important Notes:

* Backend should run on **port 5000**
* Ensure both frontend & backend are running

Concept Used:

* WebSocket Communication
* Event-based messaging
* Client-server architecture

Conclusion:

This project successfully demonstrates real-time collaboration using Socket.IO. It ensures seamless communication between users and provides a smooth editing experience.


