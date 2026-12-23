FROM alpine:3.23

ARG TARGETOS
ARG TARGETARCH

LABEL maintainer="Bo-Yi Wu <appleboy.tw@gmail.com>" \
  org.label-schema.name="Drone Gitlab CI Plugin" \
  org.label-schema.vendor="Bo-Yi Wu" \
  org.label-schema.schema-version="1.0"

LABEL org.opencontainers.image.source=https://github.com/appleboy/drone-gitlab-ci
LABEL org.opencontainers.image.description="Drone Gitlab CI"
LABEL org.opencontainers.image.licenses=MIT

RUN apk upgrade --no-cache && \
  apk add --no-cache ca-certificates && \
  rm -rf /var/cache/apk/*

RUN adduser -D -u 1000 appuser

COPY release/${TARGETOS}/${TARGETARCH}/drone-gitlab-ci /bin/

USER 1000:1000

ENTRYPOINT ["/bin/drone-gitlab-ci"]
