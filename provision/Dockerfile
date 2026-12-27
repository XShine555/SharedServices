# PostgreSQL's client plus what provision.sh calls RabbitMQ and Zitadel with.
# When the base changes, change the image tag in services/provision.yml too:
# Compose builds it only when that tag does not exist yet.
FROM postgres:17.11-alpine
RUN apk add --no-cache curl jq
