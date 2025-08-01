# 💾 LazrChain MongoDB Dump

This repository contains a database dump of the **LazrChain** project, which can be restored into a MongoDB instance — either locally or in the cloud (MongoDB Atlas).

---

## 📁 Dump Structure

- Folder: `db_dump/LazrChain/`
- Format: BSON + metadata
- Exported using: `mongodump`
- Original database name: `LazrChain`

---

## 📥 How to Restore the Dump

You can use this dump in **two ways**:

---

## 🖥️ Option 1: Restore to Local MongoDB

### 1. Install MongoDB (if not already)

Download from:  
👉 https://www.mongodb.com/try/download/community

Make sure `mongorestore` is available in your terminal.

### 2. Clone this repository

```bash
git clone https://github.com/your-username/mongo-lazrchain-dump.git
cd mongo-lazrchain-dump

### 3. Restore the database locally

mongorestore --db LazrChain ./db_dump/LazrChain

    Or, if you're on Windows:
mongorestore --db LazrChain "C:\Users\Mrkha\mongo-lazrchain-dump\db_dump\LazrChain"

Once restored, the database will be available at:
mongodb://localhost:27017/LazrChain


## ☁️ Option 2: Restore to MongoDB Atlas (Cloud)

1. Create a MongoDB Atlas account
Go to: https://www.mongodb.com/cloud/atlas → Set up a free cluster

2. Set up database access
Whitelist your IP (or 0.0.0.0/0)
Create a database user (username & password)

3. Use mongorestore with the URI
mongorestore --uri="mongodb+srv://USERNAME:PASSWORD@your-cluster.mongodb.net/LazrChain" ./db_dump/LazrChain
# Make sure to replace USERNAME, PASSWORD, and cluster details.

📌 Notes
This repo contains only the MongoDB data dump.
You can connect this database to any app (e.g. a Next.js backend) by referencing:

MONGODB_URI=mongodb://localhost:27017/LazrChain
or, if hosted on Atlas:
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@your-cluster.mongodb.net/LazrChain

Good Luck ^_^ 