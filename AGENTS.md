# AGENTS.md

## Cursor Cloud specific instructions

This repository contains a MongoDB University M103 course dataset (`university/m103/dataset/products.json`) — a ~90 MB JSONL file with 516,784 product documents. There is no application code, build system, or test suite.

### Prerequisites

MongoDB 8.0 is installed via the official apt repository. The update script handles installation idempotently.

### Starting MongoDB

```bash
mkdir -p /data/db
mongod --dbpath /data/db --bind_ip 127.0.0.1 --port 27017 &
```

Wait a few seconds for startup, then verify with:

```bash
mongosh --eval "db.runCommand({ping: 1})"
```

### Importing the dataset

```bash
mongoimport --db=m103 --collection=products --file=university/m103/dataset/products.json
```

This imports 516,784 documents into `m103.products`. The import is idempotent if the collection is dropped first (`db.products.drop()` in mongosh), otherwise it will create duplicates.

### Querying data

```bash
mongosh --eval 'use("m103"); db.products.countDocuments()'
```

### Notes

- There are no lint, test, or build commands — this is a pure dataset repository.
- The dataset contains four product types: Music (424K), Movie (70K), Bundle (22K), Software (1).
- `systemctl` does not work in the Cloud Agent container; start `mongod` directly as a background process or in a tmux session.
