<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]



<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/BeardedWonder/ProvenanceSync">
    <img src="images/logo.png" alt="Logo" width="120" height="120">
  </a>

  <h3 align="center">ProvenanceSync</h3>

  <p align="center">
    Self-hosted synchronization backend for the Provenance iOS/tvOS emulator
    <br />
    <a href="https://github.com/BeardedWonder/ProvenanceSync/wiki"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/BeardedWonder/ProvenanceSync/releases">Download</a>
    &middot;
    <a href="https://github.com/BeardedWonder/ProvenanceSync/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/BeardedWonder/ProvenanceSync/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#key-features">Key Features</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#deployment-options">Deployment Options</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#api-documentation">API Documentation</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

[![ProvenanceSync Screen Shot][product-screenshot]](https://github.com/BeardedWonder/ProvenanceSync)

ProvenanceSync is a self-hosted backend service that enables seamless synchronization of game saves, BIOS files, and ROMs across multiple devices running the Provenance emulator. It's designed to solve the critical data persistence issues on Apple TV and provide a family-friendly alternative to iCloud synchronization.

### Why ProvenanceSync?

* **Apple TV Data Persistence**: Solves the critical issue of tvOS purging game saves from cache
* **Family Sharing**: Multiple family members can share game progress without sharing Apple IDs
* **No iCloud Required**: Complete control over your data with self-hosted infrastructure
* **Real-time Sync**: WebSocket-based real-time updates across all connected devices
* **Intelligent Conflict Resolution**: Smart handling of simultaneous play sessions
* **BIOS Distribution**: Centralized BIOS repository accessible to all family devices

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Key Features

#### Core Functionality
- 🔄 **Battery State Synchronization** - Bidirectional sync of game saves with conflict resolution
- 📦 **BIOS Distribution** - Centralized repository with MD5 verification
- 🍎 **Apple TV Optimization** - Automatic cache persistence and recovery
- 🔐 **Play Session Locking** - Prevents conflicts during active gameplay
- 👨‍👩‍👧‍👦 **Family Rooms** - Shared libraries with coordinated play sessions
- ⚡ **Real-time Updates** - WebSocket notifications for instant synchronization

#### Advanced Features
- 📊 **Version History** - Track and restore previous save states
- 🎯 **Selective Sync** - Choose what to sync per game or system
- 🔍 **Conflict Detection** - Intelligent resolution strategies
- 📈 **Performance Metrics** - Monitor sync health and statistics
- 🛡️ **Security** - TLS encryption and device authentication

### Built With

* [![Go][Go-shield]][Go-url]
* [![Swift][Swift-shield]][Swift-url]
* [![Docker][Docker-shield]][Docker-url]
* [![SQLite][SQLite-shield]][SQLite-url]
* [![WebSocket][WebSocket-shield]][WebSocket-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

Follow these instructions to set up ProvenanceSync on your local network or cloud server.

### Prerequisites

Choose one of the following deployment methods:

#### Option 1: Native Installation
* Go 1.21 or higher
  ```sh
  # macOS
  brew install go

  # Linux
  sudo apt install golang-go
  ```

#### Option 2: Docker
* Docker and Docker Compose
  ```sh
  # Install Docker Desktop (macOS/Windows)
  # https://www.docker.com/products/docker-desktop

  # Linux
  curl -fsSL https://get.docker.com | sh
  ```

#### Option 3: Home Assistant Add-on
* Home Assistant OS or Supervised installation

### Installation

#### From Source

1. Clone the repository
   ```sh
   git clone https://github.com/BeardedWonder/ProvenanceSync.git
   cd ProvenanceSync
   ```

2. Build the server
   ```sh
   go build -o provenance-sync cmd/server/main.go
   ```

3. Create configuration file
   ```sh
   cp config.example.yaml config.yaml
   # Edit config.yaml with your settings
   ```

4. Run the server
   ```sh
   ./provenance-sync
   ```

#### Using Docker

1. Clone the repository
   ```sh
   git clone https://github.com/BeardedWonder/ProvenanceSync.git
   cd ProvenanceSync
   ```

2. Build and run with Docker Compose
   ```sh
   docker-compose up -d
   ```

3. The server will be available at:
   - HTTP API: `http://localhost:8080`
   - WebSocket: `ws://localhost:8081`

### Deployment Options

#### 1. Docker Container
```yaml
# docker-compose.yml
version: '3.8'
services:
  provenance-sync:
    build: .
    ports:
      - "8080:8080"  # HTTP API
      - "8081:8081"  # WebSocket
    volumes:
      - ./data:/app/data
      - ./config.yaml:/app/config.yaml
    restart: unless-stopped
```

#### 2. Systemd Service (Linux)
```ini
# /etc/systemd/system/provenance-sync.service
[Unit]
Description=Provenance Sync Server
After=network.target

[Service]
Type=simple
User=provenance
WorkingDirectory=/opt/provenance-sync
ExecStart=/opt/provenance-sync/provenance-sync
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:
```sh
sudo systemctl daemon-reload
sudo systemctl enable provenance-sync
sudo systemctl start provenance-sync
```

#### 3. Home Assistant Add-on
```yaml
# config.yaml for Home Assistant add-on
name: "ProvenanceSync"
description: "Self-hosted sync for Provenance emulator"
version: "1.0.0"
slug: "provenance_sync"
arch:
  - aarch64
  - amd64
ports:
  8080/tcp: 8080
  8081/tcp: 8081
options:
  family_id: "my-family"
  auth_enabled: true
schema:
  family_id: str
  auth_enabled: bool
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

### Provenance App Configuration

1. Open Provenance on your iOS/tvOS device
2. Navigate to **Settings** > **Synchronization**
3. Enable **Self-Hosted Sync**
4. Enter your server details:
   - **Server URL**: `http://your-server-ip:8080`
   - **Family ID**: Your chosen family identifier
   - **Device Name**: A friendly name for this device

### Basic Operations

#### Sync Battery States
Battery states (game saves) are automatically synchronized:
- Before launching a game
- After exiting a game
- Periodically during gameplay (configurable)

#### BIOS Management
BIOS files are automatically downloaded when needed:
- On first game launch requiring specific BIOS
- When BIOS is updated on server
- Manual refresh available in settings

#### Conflict Resolution
When conflicts are detected:
1. The app will prompt for resolution strategy
2. Options include: Use Local, Use Remote, or Manual Merge
3. Conflicted versions are backed up automatically

### Advanced Configuration

#### Environment Variables
```bash
PROVENANCE_SYNC_PORT=8080
PROVENANCE_SYNC_WS_PORT=8081
PROVENANCE_SYNC_DATA_DIR=/data
PROVENANCE_SYNC_LOG_LEVEL=info
PROVENANCE_SYNC_TLS_ENABLED=true
PROVENANCE_SYNC_TLS_CERT=/certs/cert.pem
PROVENANCE_SYNC_TLS_KEY=/certs/key.pem
```

#### Configuration File
```yaml
# config.yaml
server:
  http_port: 8080
  ws_port: 8081
  tls:
    enabled: false
    cert_file: ""
    key_file: ""

storage:
  data_dir: "./data"
  max_file_size: "100MB"
  enable_compression: true

sync:
  conflict_strategy: "newest_wins"  # newest_wins, manual, or lock_based
  lock_timeout: "5m"
  version_history_limit: 10

security:
  auth_required: true
  allowed_families:
    - "family1"
    - "family2"
  device_registration: true

logging:
  level: "info"  # debug, info, warn, error
  format: "json" # json or text
  file: "./logs/provenance-sync.log"
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- API DOCUMENTATION -->
## API Documentation

### Battery State Endpoints

#### Get Battery State
```http
GET /api/v1/battery/{gameID}
```

#### Upload Battery State
```http
POST /api/v1/battery/{gameID}
Content-Type: application/octet-stream

[Binary save data]
```

#### Acquire Play Lock
```http
POST /api/v1/battery/{gameID}/lock
{
  "device_id": "iPhone-User1",
  "duration": 300
}
```

#### Release Play Lock
```http
DELETE /api/v1/battery/{gameID}/lock
{
  "device_id": "iPhone-User1"
}
```

### BIOS Management Endpoints

#### List Available BIOS
```http
GET /api/v1/bios
```

#### Download BIOS File
```http
GET /api/v1/bios/{system}/{filename}
```

#### Upload BIOS (Admin)
```http
POST /api/v1/bios/{system}
Content-Type: multipart/form-data
```

### WebSocket Events

Connect to `ws://server:8081/api/v1/ws` for real-time updates:

```javascript
// Example WebSocket client
const ws = new WebSocket('ws://localhost:8081/api/v1/ws');

ws.on('message', (data) => {
  const event = JSON.parse(data);
  switch(event.type) {
    case 'battery.updated':
      // Handle battery state update
      break;
    case 'battery.locked':
      // Handle play session lock
      break;
    case 'device.online':
      // Handle device coming online
      break;
  }
});
```

### Event Types
- `battery.updated` - Battery state has been updated
- `battery.locked` - Game is locked for play
- `battery.unlocked` - Game lock released
- `bios.available` - New BIOS file available
- `device.online` - Device connected
- `device.offline` - Device disconnected

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ROADMAP -->
## Roadmap

### Phase 1: Core Infrastructure ✅
- [x] Basic Go server setup
- [x] REST API implementation
- [x] File storage system
- [x] WebSocket support

### Phase 2: Battery State Sync 🚧
- [x] Upload/download endpoints
- [x] Lock mechanism
- [ ] Conflict detection
- [ ] Version history

### Phase 3: BIOS Distribution 📋
- [ ] BIOS repository management
- [ ] MD5 verification
- [ ] Automatic distribution
- [ ] Admin upload interface

### Phase 4: Apple TV Optimization 📋
- [ ] Cache persistence strategy
- [ ] Background refresh tasks
- [ ] Automatic restoration
- [ ] Priority file management

### Phase 5: Advanced Features 📋
- [ ] Family room management
- [ ] ROM sharing (optional)
- [ ] Cloud backup integration
- [ ] Analytics dashboard
- [ ] Mobile app for management

### Future Enhancements
- [ ] Multi-region support
- [ ] Peer-to-peer sync option
- [ ] Emulator state synchronization
- [ ] Achievement tracking
- [ ] Play statistics

See the [open issues](https://github.com/BeardedWonder/ProvenanceSync/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Setup

1. Install development dependencies
   ```sh
   go mod download
   make dev-deps
   ```

2. Run tests
   ```sh
   make test
   ```

3. Run with hot reload
   ```sh
   make dev
   ```

### Code Style
- Follow Go standard formatting (`gofmt`)
- Use meaningful variable names
- Add tests for new features
- Update documentation

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

BeardedWonder - [@BeardedWonder](https://github.com/BeardedWonder)

Project Link: [https://github.com/BeardedWonder/ProvenanceSync](https://github.com/BeardedWonder/ProvenanceSync)

Related Projects:
- [Provenance Emulator](https://github.com/Provenance-Emu/Provenance) - The iOS/tvOS emulator frontend

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Provenance Team](https://github.com/Provenance-Emu) - For creating the amazing emulator
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) - README template inspiration
* [Gin Web Framework](https://github.com/gin-gonic/gin) - HTTP framework for Go
* [Gorilla WebSocket](https://github.com/gorilla/websocket) - WebSocket implementation
* [SQLite](https://www.sqlite.org/) - Embedded database
* [Docker](https://www.docker.com/) - Containerization platform

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/BeardedWonder/ProvenanceSync.svg?style=for-the-badge
[contributors-url]: https://github.com/BeardedWonder/ProvenanceSync/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/BeardedWonder/ProvenanceSync.svg?style=for-the-badge
[forks-url]: https://github.com/BeardedWonder/ProvenanceSync/network/members
[stars-shield]: https://img.shields.io/github/stars/BeardedWonder/ProvenanceSync.svg?style=for-the-badge
[stars-url]: https://github.com/BeardedWonder/ProvenanceSync/stargazers
[issues-shield]: https://img.shields.io/github/issues/BeardedWonder/ProvenanceSync.svg?style=for-the-badge
[issues-url]: https://github.com/BeardedWonder/ProvenanceSync/issues
[license-shield]: https://img.shields.io/github/license/BeardedWonder/ProvenanceSync.svg?style=for-the-badge
[license-url]: https://github.com/BeardedWonder/ProvenanceSync/blob/master/LICENSE
[product-screenshot]: images/screenshot.png
[Go-shield]: https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white
[Go-url]: https://golang.org/
[Swift-shield]: https://img.shields.io/badge/Swift-FA7343?style=for-the-badge&logo=swift&logoColor=white
[Swift-url]: https://swift.org/
[Docker-shield]: https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white
[Docker-url]: https://www.docker.com/
[SQLite-shield]: https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white
[SQLite-url]: https://www.sqlite.org/
[WebSocket-shield]: https://img.shields.io/badge/WebSocket-000000?style=for-the-badge&logo=websocket&logoColor=white
[WebSocket-url]: https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API