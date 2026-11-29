# IO Chat App

**Name:** [Jhun Lee L. Sanchez]  
**Section:** [BSCS2A]  

## Description
IO Chat is a real-time web messaging application developed using Node.js, Express, and Socket.IO, enabling instant communication between users directly in their browsers.

## Bonus Feature
Nickname on Every Message
I added a nickname feature that was not included in the original version shown in the video. Before sending a message, each user enters a nickname. I kept the original chat structure and added a nickname input. The browser now sends the nickname together with the message through the existing Socket.IO event, and the server broadcasts both values so every chat message displays the sender's nickname. This makes it easier to identify who sent each message when multiple people are chatting.

## How to Run
1. Clone or download this repository.
2. Open the project folder in a terminal.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the server:
   ```bash
   node server.js
   ```
5. Open your browser and go to `http://localhost:3000`.

## Screenshot
![Chat App Screenshot]()

