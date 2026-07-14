# ShardVault

A secure distributed storage system that encrypts, shards, and distributes files across multiple peer nodes to provide reliable, fault-tolerant, and decentralized storage.

Unlike traditional storage systems that rely on a single server, ShardVault stores encrypted fragments of files across multiple independent nodes. Even if some nodes become unavailable, files can still be reconstructed using Reed–Solomon erasure coding.

![P2P Network](./image.jpg)

## Features

- Secure file encryption using **AES-256-GCM**
- RSA-based key protection
- Reed–Solomon erasure coding for fault tolerance
- Distributed storage across multiple peer nodes
- Coordinator-based metadata management
- REST APIs for file operations
- Interactive web dashboard for monitoring storage nodes
- Automatic node health monitoring through heartbeat mechanism

## Architecture

```
ShardVault/
├── server/        # Coordinator service
├── peer/          # Peer node service
├── shared/        # Shared utilities (crypto, encoding, schemas)
├── ui/            # Next.js dashboard
├── tests/         # Test suite
└── start.sh       # Local multi-node launcher
```

The architecture is divided into a coordinator and multiple peer nodes. The coordinator is responsible for tracking node availability, maintaining metadata, and deciding how shards are distributed. Peer nodes are responsible for storing encrypted shards and serving them when requested.

This separation keeps responsibilities clear and allows the system to scale horizontally by simply adding more nodes.

### Coordinator

The coordinator acts as the control plane of the system.

Responsibilities:

- Registers peer nodes
- Tracks node health
- Maintains metadata
- Decides shard placement
- Coordinates file reconstruction

The coordinator **never stores plaintext files**.

### Peer Nodes

Each peer node acts as a storage server.

Responsibilities:

- Stores encrypted file shards
- Returns shards when requested
- Sends heartbeat messages
- Reports available storage capacity

---

## How It Works

### Upload

```
User Upload
      │
      ▼
Encrypt File (AES-256)
      │
      ▼
Split into 6 Shards
      │
      ▼
Generate Redundant Shards
      │
      ▼
Distribute Across Peer Nodes
      │
      ▼
Coordinator Stores Metadata
```

### Download

```
User Request
      │
      ▼
Coordinator Finds Available Shards
      │
      ▼
Retrieve Minimum Required Shards
      │
      ▼
Reconstruct Original File
      │
      ▼
Decrypt
      │
      ▼
Return File
```

---

## Tech Stack

### Backend

- Python
- FastAPI

### Frontend

- Next.js
- React

### Security

- AES-256-GCM
- RSA
- SHA Hashing
- JWT Authentication

### Storage

- Reed–Solomon Encoding
- Distributed Peer-to-Peer Architecture

## Quick Start

Clone the repository

```bash
git clone https://github.com/Ayushiii-Maurya/ShardVault.git
cd ShardVault
```

Start the local distributed environment

```bash
chmod +x start.sh
./start.sh
```

The script launches:

- Coordinator
- Multiple peer nodes
- Web dashboard

allowing you to experiment with distributed storage locally.

---

## Configuration

The project is configured using environment variables.

Example:

```env
DSS_ADMIN_PASSWORD=<strong-password>
DSS_SERVER_HOST=0.0.0.0
DSS_SERVER_PORT=8000

DSS_COORDINATOR_URL=http://localhost:8000

DSS_NODE_PORT=8100

DSS_DATA_SHARDS=4
DSS_TOTAL_SHARDS=6
```

Before deployment, update:

- Admin password
- JWT secret
- Coordinator URL
- Storage paths

---

## Security

ShardVault protects data using multiple security layers.

- Files are encrypted before leaving the client.
- Encryption keys are protected using RSA.
- Individual storage nodes never have access to complete files.
- Data integrity is verified using cryptographic hashing.
- Metadata is managed separately from encrypted data.

---

## Fault Tolerance

The system uses a shard-based redundancy model. For example, with 6 total shards and 4 required shards, the system can tolerate up to 2 node failures without losing data. This trade-off between redundancy and storage overhead can be adjusted depending on requirements.

## Contributing

Contributions are welcome. You can fork the repository, create a new branch for your changes, and open a pull request. Adding tests alongside new features or fixes helps maintain stability.
