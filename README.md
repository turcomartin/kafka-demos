# kafka-demos

Small apps to learn [Apache Kafka](https://kafka.apache.org/documentation/) by playing with it. You start one with Docker, do something on a page, and watch the events arrive.

| Demo | What you see |
| --- | --- |
| [url-shortener](url-shortener/) | A page where each value you save in Redis, or delete from it, sends an event to a Kafka topic. The latest events show next to your data |

These are toy projects, made to learn the tools and not to run in production.

## Start here

You need [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

```sh
git clone https://github.com/turcomartin/kafka-demos.git
cd kafka-demos/url-shortener
docker compose up --build
```

Then open http://localhost:8501. The [demo's README](url-shortener/README.md) tells you what to try.

## License

[MIT](LICENSE)
