# =========================
# Build stage
# =========================
FROM golang:1.26-alpine AS builder

WORKDIR /app

# Copy dependency files first
COPY go.mod go.sum ./

RUN go mod download

# Copy source code
COPY . .

# Build the application
RUN CGO_ENABLED=0 GOOS=linux go build -o notification-service ./cmd/server


# =========================
# Runtime stage
# =========================
FROM alpine:3.22

WORKDIR /app

# Install CA certificates for HTTPS/TLS communication
RUN apk --no-cache add ca-certificates

# Create a dedicated non-root user and group
RUN addgroup -S -g 10001 appgroup && \
    adduser -S -D -H -u 10001 -G appgroup appuser

COPY --from=builder /app/notification-service .

# Run application as non-root
USER 10001:10001

CMD ["./notification-service"]