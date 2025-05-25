# 🎮 Matchmaker for Roblox

**Matchmaker** is a modular, region-aware matchmaking system for Roblox games. Built with scalability, private server support, and Promise-based async handling in mind, this tool helps you match players quickly and reliably — whether for solo play, duos, or custom party configurations.

> 💡 Ideal for competitive, co-op, or session-based games that require flexible queueing and server coordination.

---

## ✨ Key Features

- ✅ **Region-based queues** for optimized latency and fairness  
- 🔁 **Promise-powered async flow** using robust error handling  
- 🧠 **Custom matchmaking logic** with support for solo, duo, or group matchmaking  
- 🔐 **Private server teleportation** with persistent match data in MemoryStore  
- 💾 **Reconnection support** using DataStore for queue and match recovery  
- ⚙️ **Coordinator-based matchmaking**, ensuring only one server handles match creation

---

## 📚 Getting Started

Start with the [**Examples Page ➜**](./examples.md)  
Explore real-world use cases including solo and duo matchmaking, teleport hooks, and persistent party handling.

---

## 🔍 API Reference

View the full [**API Documentation ➜**](./api.md)  
Includes function signatures, expected parameters, and return values for `MatchMakerService`, `RegionalQueue`, and `PrivateServer`.

---

## 🧪 Status

> This is the initial release. It’s been tested on a small scale and may not yet handle every edge case.  
> Feedback and contributions are welcome — especially around Promise usage or architecture improvements.