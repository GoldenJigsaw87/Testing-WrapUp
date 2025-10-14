# 🦇 CallingBatman API

Welcome to **CallingBatman**, an educational Express.js API built to help students learn and practice API testing with **Postman** — because sometimes, debugging needs a hero.  

This API simulates Gotham’s emergency protocol for contacting Batman via the Bat-signal. It includes several routes, basic authentication (hashed keys), and even access to *classified* Batman imagery... if you know how to unlock it.  

---

## 📁 Project Structure

callingbatman/
│
├── assets/           # Contains miscellaneous Batman pictures
├── main.js           # Entry point for the Express server
├── package.json
└── README.md

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/ADET-Practicum/CallingBatman
cd callingbatman
```

### Installing Dependencies
Make sure you have Node.js installed, then run
```bash
npm install
```

### Start the Server
```bash
node main.js
```
### Access the API
By default the API runs on:
```bash
http://localhost:3000
```

### Assets

The assets/ folder contains classified visual evidence of Batman in action.
Only those who correctly activate the Bat-signal and provide proper credentials may access them.
If you stumble across this folder manually... well, let’s just say Batman doesn’t take kindly to snooping.

### 🎓 Educational Purpose

This project was created to help students learn:

Express.js route handling

GET vs POST methods

Basic request validation and authentication

File serving and conditional logic

How to test and interact with APIs using Postman

For more on how to use Postman for API testing, visit:
Postman’s official API testing guide

https://learning.postman.com/docs/writing-scripts/script-references/test-examples/

### Tech Stack

Node.js

Express.js

Crypto (for hashing)

Path & FS (for static file access)

### 🦇 Author’s Note

Use responsibly. Gotham is counting on you.
If the Bat-signal lights up, it’s already too late to refactor.