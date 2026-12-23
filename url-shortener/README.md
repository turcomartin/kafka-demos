# Track Redis changes with Kafka

A toy project to see how Kafka, Redis and Streamlit work together. You save key and value pairs in Redis from a web page. Each time you add or delete one, the app also sends a message to Kafka, so any other service that listens can react.

## Run it

You need [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

```sh
docker compose up --build
```

Then open http://localhost:8501.

## What to try

1. Type a key and a value, and press **Submit**. The pair shows up in the table on the left, and the event shows up on the right.
2. Press ❌ next to a pair. A new event shows up in the delete list.
3. Turn on **Show Full Kafka Events** to see the whole message, with its topic and offset.
4. Press **Clean Topics** to delete both topics and start again.

## How it works

```
             ┌──▶ Redis   (keeps your keys and values)
Streamlit ───┤
             └──▶ Kafka   (new_url_shortener, delete_url_shortener)
                    │
                    └──▶ the page reads the latest events back
```

| Part | What it does here | Port |
| --- | --- | --- |
| [Streamlit](https://streamlit.io) (`streamlit_app/`) | The page you use. It writes to Redis, sends the events and shows them | 8501 |
| [Kafka](https://kafka.apache.org/documentation/) | The message broker. It groups messages in *topics*, so a service reads only what it cares about. Here there is one topic for new pairs and one for deleted pairs | 9092 |
| Redis | The database | 6379 |
| FastAPI (`url_redirect/`, optional) | Looks up a key and sends your browser to the address saved under it, at `/short_url/<key>` | 8000 |

## Known limits

- The FastAPI service looks for Redis at `localhost`, so it can't find it from inside Docker Compose. Change the host to `redis` in `url_redirect/main.py` if you want to try the redirects there.
- One broker, no passwords and no tests. Keep it on your own machine.
