# ATAW Chat: LAN Instant Messaging System

A client–server instant messaging application for local area networks, built with **Qt 6** and **C++17**. It was developed as my undergraduate final-year project (B.Eng. Software Engineering, Chongqing Normal University, 2024), with the aim of giving organisations an internal chat tool that keeps messages off public messaging platforms.

The interface follows the layout of WeChat. The repository contains both the desktop client and the server with its admin console.

<p align="center">
  <img src="docs/chat_group.jpg" width="720" alt="Group chat window">
</p>
<p align="center"><sub>Group chat window (avatars blurred for privacy)</sub></p>

## Features

**Client**
- Sign up, log in with "remember password", password reset, and configurable server address and ports
- One-to-one and group chat with text, emoji, images and files; file transfer shows progress and supports later download
- Offline messages: messages to offline users are cached on the server and delivered when they log in
- Friend management: search by ID, friend requests, custom friend groups, moving and deleting contacts, sorting by ID or name, online/offline notifications
- Group management: create groups, join by group ID, view members
- Conversation list with pinning, deletion and local chat history
- Extras: screen capture, weather lookup, calendar, avatar upload with cropping, and switchable chat-bubble styles

**Server (admin console)**
- Admin login, user management (view, add, edit, delete users) and group overview
- Live view of message/file server status and users going online or offline
- Database backup and restore

<p align="center">
  <img src="docs/image.png" width="480" alt="Login window">
</p>

## Architecture

```
┌────────────── Client (Qt Widgets) ──────────────┐            ┌──────────── Server ────────────┐
│ UI layer: login · leftBar · midw · rightw        │            │ TcpMsgServer   (port 60100)    │
│ App layer: signals/slots, message dispatch (FSM) │  TCP/JSON  │ TcpFileServer  (port 60101)    │
│ Comm layer: 1 message socket + 1 file socket     │ ◄────────► │ ClientSocket / FileSocket      │
│            per open chat window                  │            │ Database (SQLite, singleton)   │
│ Data layer: local SQLite cache (singleton)       │            │ Admin console (Qt Widgets)     │
└──────────────────────────────────────────────────┘            └────────────────────────────────┘
```

- **Two TCP servers.** Chat messages and file transfer use separate servers so that large transfers do not block messaging. Each client keeps one message socket; each open chat window gets its own file socket, which is created only when the window is opened.
- **JSON protocol.** Every packet is a JSON object with a message `type` and a `data` payload. Client and server share one enum (`type.h`) of about 40 message types: register, login, add friend, create group, send message, send file, fetch offline messages, and so on. On receipt, each side reads the type and dispatches to a handler, in the style of a finite state machine.
- **File transfer format.** A file is sent as a header (total size, file-name size and timestamp, each 64-bit), followed by the file name and then the byte stream.
- **Routing.** All traffic passes through the server, which looks up the receiver's socket by user ID and forwards the packet, or stores it in the `UnreadMsg` table if the receiver is offline.
- **Persistence.** The server uses SQLite tables `UserInfo`, `GroupInfo`, `Friendship`, `GroupUser`, `FileSent` and `UnreadMsg`. The client caches friends, groups, friend groups and message history locally to reduce round trips.
- **Custom UI.** Conversation lists and chat bubbles are custom `QListWidget` items painted with `QPainter`, following Qt's model/view approach.

## Project structure

```
chat_server/          Server and admin console
  tcpServer.*         TcpServer base class, TcpMsgServer, TcpFileServer
  clientsocket.*      Per-client message/file sockets, JSON parsing and dispatch
  database.*          SQLite access (singleton)
  type.h              Shared message-type enums
chat_Client/          Desktop client
  login/              Login, registration, password reset, network settings
  midw/               Conversation list, contacts, add friend/group, create group
  rightw/             Chat window, bubbles, emoji, input box
  CutScreen/          Screen capture
  weather/            Weather lookup
  lunarcalendarwidget/ Calendar
  tcp_manage.*        Client message/file sockets
  sql_manage.*        Local SQLite cache (singleton)
```

## Build and run

Requirements: Qt 6 (developed with Qt 6.4.2, modules `core gui widgets network sql`) and a C++17 compiler. It was developed and tested on Manjaro Linux.

1. Open `chat_server/chat_server.pro` in Qt Creator, then build and run it. The server listens on port **60100** (messages) and **60101** (files).
2. Open `chat_Client/chat_Client.pro`, then build and run it. Use the network settings button on the login screen to enter the server IP and ports.
3. Register an account (the server assigns a user ID), then log in. Run several clients to chat between users.

## Testing

Black-box functional, interface and security tests (login with wrong credentials, logout) were carried out with several clients on one LAN. The core features worked as designed; the detailed test cases are in the thesis.

## Limitations and future work

- No voice or video calls.
- The server handles all clients in the Qt event loop; for higher concurrency, I/O multiplexing (`epoll`) and a worker thread pool would be the next step (see my [Webserver](https://github.com/heluxi/Webserver) project for that design).
- Traffic and stored data are not encrypted.
- The `build-*` folders are Qt Creator build output and are not needed to build the project.

## Acknowledgements

Thanks to my supervisor, Associate Prof. Zhang Yang. The icon-font helper (`iconhelper`) is adapted from an open-source Qt component by feiyangqingyun.
