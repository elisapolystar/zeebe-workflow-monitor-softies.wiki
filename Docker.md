## Compose specification

The project is designed to run on top of Docker and can be launched with Docker Compose. The Docker Compose configuration file uses Compose notation 3.6 of Compose V1. Since Compose V2 was released on July 2023, this specification is now somewhat outdated, but we decided to use it since the specifications are backwards compatible with the Docker Engine and were also unsure how widely Compose V2 was still supported at the start of development.

## Compose configuration file

The following text will go through all the configured services and describe them in short.

### Networks and volumes

A single Docker network named `devenv` is defined which to all services connect to. Two Docker volumes are configured named as `exporters` and `postgres`. The usage of these two volumes are defined in more detail below.

### `backend`

Includes the backend component which handles Kafka, DB, and frontend communication. Is build from source on top of the Golang image.

### `frontend`

Image used for frontend functionality. Is build from source on top of the Node image.

### `dbclean`

Image which runs the DB cleaning service that removes older entries from the database. Is build from source on top of the Golang image.

### `zookeeper`

Zookeeper service which Kafka connects to. Zookeeper tracks and synchronizes Kafka nodes in a distributed system. Uses a Bitnami maintained image which receives security updates nightly.

### `kafka`

Kafka message queue service. Uses a Bitnami maintained image which receives security updates nightly.

### `kafka-setup`

Waits for `kafka` service to start and then reads startup script and topic list from disk. The startup script creates topics into the Kafka clusters which are listed on the topic list file. Runs on another instance of the Kafka image which has an internal script for topic creation.

### `get-kafka-exporter`