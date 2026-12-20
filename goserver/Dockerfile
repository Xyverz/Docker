FROM scratch
FROM golang:latest AS builder
COPY go.mod main.go /src/
RUN cd /src && CGO_ENABLED=0 go build -o goserver .

FROM debian:stable-slim
COPY --from=builder /src/goserver /bin/goserver
ENV PORT=8991
CMD ["/bin/goserver"]
