# Web Development Assignment – Personal Website & Real‑Time Chat Application

Author: Aun Amin**

## 1. Overview

This project includes a simple three‑page website and a real‑time chat application using HTML, CSS, JavaScript, Node.js, and Socket.io.

Pages:

index.html – Home

about.html – About me

chat.html – Chat interface

The chat supports real‑time messages, active users, join/leave notifications, and typing indicators.

## 2. Development Approach

Website

Semantic HTML5 structure (header, nav, main, section, footer).

One shared stylesheet for consistent design.

Mobile‑first layout with media queries.

Responsive images using max-width: 100%.

Chat Application

Socket.io handles real‑time communication.

client.js manages message display, user list updates, notifications, and typing indicators.

Server broadcasts events to all connected clients.

## 3. Client–Server Communication

Connection

Client connects automatically:

const socket = io();

Messages

Client emits "chat message".

Server broadcasts to all users.

Clients render the message.

User List

Server stores usernames.

Sends updated list to all clients.

Client re‑renders the sidebar.

Notifications

"user connected" and "user disconnected" events.

Client displays timestamped messages.

Typing Indicator

Client emits "typing" while typing.

Other users see “X is typing…”.

Timeout stops the indicator.

## 4. Challenges

Understanding Events

Learning how Socket.io events flow between client and server was confusing at first.

User List Sync

Early versions duplicated users or didn’t remove them. Fixed by re‑rendering from the server’s full list.

Typing Indicator

Timing and ignoring my own typing events required a simple timeout and a Set().

HTML Validation

Incorrect placement of <link> tags caused validation errors, fixed by restructuring.

## 5. How to Run

Requirements

Node.js

Socket.io (installed via npm)

Steps

Install dependencies:

npm install

Start server:

node index.js

Open in browser:

http://localhost:3000/chat.html

Open multiple tabs to test real‑time features.

## 6. Summary

This project helped me learn semantic HTML, responsive CSS, and the basics of real‑time communication with Socket.io. It improved my understanding of how client and server exchange events in a live chat system.