# MeshMint 🍃

MeshMint manages and rotates Wi-Fi credentials for mobile devices so they stay connected as they move.

I built this to solve a specific problem: devices dropping connections when they shouldn't. Instead of asking users to manually switch networks, MeshMint handles it in the background by managing router BSSIDs directly.

### What it does

- **Background rotation**: It updates Wi-Fi configurations and switches BSSIDs without asking the user to do anything.
- **Real-time signaling**: The mobile app stays synced with the Node.js backend via WebSockets.
- **Clean interface**: The mobile UI is built with React Native and uses a glassmorphic design that actually feels native.
- **Secure setup**: It keeps credentials out of the codebase. Everything sensitive stays on your local machine.

### Tech Stack

- **Client**: React Native / Vite / React
- **Server**: Node.js, Express, WebSockets
- **Ops**: Nginx, Docker

### Copyright and License

Copyright (c) 2026 MeshMint. All Rights Reserved.
This repository serves as the official project presence. The source code is closed-source and proprietary.
