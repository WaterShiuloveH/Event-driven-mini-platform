# --- build stage ---
FROM rust:1.85 AS builder
WORKDIR /app
COPY Cargo.toml Cargo.lock* ./
COPY src ./src
RUN cargo build --release

# --- runtime stage ---
FROM debian:bookworm-slim
WORKDIR /app
COPY --from=builder /app/target/release/api-gateway /app/api-gateway
ENV PORT=8080
EXPOSE 8080
CMD ["/app/api-gateway"]
