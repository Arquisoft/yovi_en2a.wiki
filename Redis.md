## What is Redis?
Redis (Remote Dictionary Server) is an open-source, in-memory data structure store. It is commonly used as:

- A cache

- A session store

- A message broker

- A lightweight NoSQL database

Unlike traditional databases that read and write primarily to disk, Redis stores data in memory, which makes it extremely fast (sub-millisecond response times).

## Why We Use Redis in This Project

In our application, Redis is used primarily for caching Running Games State, so we ensure a quick access. Games in redis expire automatically after a defined TTL (Time To Live).

## How Redis Is Configured

Redis runs as a separate service on the server. It is installed and started independently from any dependency, though the gameManager docker uses it as a dependency.
