# MiniRAFT Board

A Distributed Real-Time Collaborative Drawing Board built using a Mini-RAFT Consensus Protocol. The system allows multiple users to draw simultaneously while ensuring consistency, fault tolerance, and high availability through leader election and log replication.

## Features

- Real-time collaborative drawing using WebSockets
- Mini-RAFT based leader election
- Distributed log replication
- Automatic failover on leader failure
- State synchronization for restarted replicas
- Zero-downtime recovery
- Dockerized microservice architecture
- Consistent canvas state across all clients

---


## Application Interface

### Collaborative Drawing Board

<img width="1918" height="982" alt="Screenshot 2026-06-06 011323" src="https://github.com/user-attachments/assets/0f0b456a-3021-44a1-969d-368f48d8301b" />


The frontend provides a real-time collaborative canvas where users can draw simultaneously. All committed drawing strokes are instantly synchronized across connected clients.

---

### Replica Cluster Monitoring

<img width="1412" height="592" alt="Screenshot 2026-06-06 011309" src="https://github.com/user-attachments/assets/9725e055-3934-4ef5-a6ba-65138a9f2e95" />


The replica nodes continuously exchange heartbeats and participate in leader elections. The logs display node states, terms, and current cluster leadership.

---

## Workflow

1. All replicas start as **Followers**.
2. If a follower misses heartbeats, it becomes a **Candidate**.
3. The candidate requests votes from other replicas.
4. A majority vote elects a **Leader**.
5. Client drawing events are sent to the Gateway.
6. Gateway forwards requests to the Leader.
7. Leader replicates the drawing event to follower replicas.
8. After majority acknowledgement, the event is committed.
9. Gateway broadcasts the committed update to all connected clients.

---
---

# 🏗 System Architecture

```text
                 +------------------+
                 |     Frontend     |
                 |  HTML5 Canvas    |
                 +---------+--------+
                           |
                           |
                    WebSocket
                           |
                           ▼
                 +------------------+
                 |     Gateway      |
                 | Load Router      |
                 | Leader Discovery |
                 +---------+--------+
                           |
     ---------------------------------------------
     |                     |                     |
     ▼                     ▼                     ▼

+------------+      +------------+      +------------+
| Replica 1  |      | Replica 2  |      | Replica 3  |
| Follower   |      | Leader     |      | Follower   |
+------------+      +------------+      +------------+

     <------ Heartbeats / Elections ------>

     <------ Log Replication ------------->

```
## Fault Tolerance

### Leader Failure

- Followers detect missing heartbeats.
- A new election begins automatically.
- A new leader is elected without affecting connected users.

### Replica Restart

- Rejoining replica requests missing log entries.
- Leader synchronizes committed logs.
- Replica safely rejoins the cluster.

### High Availability

Even if a replica stops functioning, the remaining replicas continue serving requests, ensuring uninterrupted operation.

---

## Edge Cases Handled

- Leader crash during operation
- Split votes during elections
- Outdated leader rejoining the cluster
- Replica restart with incomplete logs
- Simultaneous client requests
- Follower failures while maintaining majority quorum
- Automatic recovery after node restart

---

## Technologies Used

### Frontend
- HTML5 Canvas
- CSS
- JavaScript

### Backend
- Node.js
- Express.js
- WebSocket

### Infrastructure
- Docker
- Docker Compose

### Distributed Systems Concepts
- Mini-RAFT Consensus
- Leader Election
- Log Replication
- Heartbeat Mechanism
- State Synchronization
- Fault Tolerance

---

## Running the Project

Build and start all services:

```bash
docker-compose up --build
```

Stop all services:

```bash
docker-compose down
```

View container logs:

```bash
docker-compose logs -f
```

---

## Project Highlights

- Real-time collaborative drawing
- Distributed microservice architecture
- Automatic leader election
- Log replication with majority consensus
- Fault-tolerant design
- Dockerized deployment
- Zero-downtime failover
- Consistent canvas state across replicas
