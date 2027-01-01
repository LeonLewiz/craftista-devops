FROM golang:1.21-alpine AS builder

WORKDIR /app

ENV GIN_MODE=release

COPY go.mod go.sum ./
ENV GOPROXY=https://goproxy.io,direct
RUN go mod download

COPY . .

RUN go build -o app

FROM alpine:3.25

WORKDIR /app

COPY --from=builder /app/app .
COPY --from=builder /app/data ./data
COPY --from=builder /app/static ./static
COPY --from=builder /app/templates ./templates

RUN adduser -D appuser
USER appuser
EXPOSE 8080

CMD ["./app"]