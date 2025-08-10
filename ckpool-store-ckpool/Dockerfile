# Multi-stage build for CKPool
FROM ubuntu:22.04 AS builder

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive

# Install build dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    autoconf \
    automake \
    libtool \
    pkg-config \
    libjansson-dev \
    libssl-dev \
    libpq-dev \
    yasm \
    && rm -rf /var/lib/apt/lists/*

# Clone and build CKPool
WORKDIR /tmp
RUN git clone https://bitbucket.org/ckolivas/ckpool.git
WORKDIR /tmp/ckpool

# Configure and build
RUN ./autogen.sh && \
    ./configure --prefix=/usr/local && \
    make -j$(nproc) && \
    make install DESTDIR=/install

# Runtime stage
FROM ubuntu:22.04

# Install runtime dependencies only
RUN apt-get update && apt-get install -y \
    libjansson4 \
    libssl3 \
    libpq5 \
    postgresql-client \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Create ckpool user and group
RUN groupadd -r ckpool && \
    useradd -r -g ckpool -s /bin/false -c "CKPool user" ckpool

# Copy built binaries from builder stage
COPY --from=builder /install/usr/local/ /usr/local/

# Create directories with all subdirectories CKPool needs
RUN mkdir -p /var/log/ckpool/users \
             /var/log/ckpool/pool \
             /var/log/ckpool/block \
             /var/log/ckpool/share \
             /var/log/ckpool/auth \
             /etc/ckpool \
             /var/lib/ckpool \
             /tmp/ckpool

# Set proper ownership and permissions
RUN chown -R ckpool:ckpool /var/log/ckpool /var/lib/ckpool /tmp/ckpool && \
    chmod -R 755 /var/log/ckpool /tmp/ckpool

# Copy configuration and scripts
COPY ckpool.conf /etc/ckpool/ckpool.conf
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
COPY healthcheck.sh /usr/local/bin/healthcheck.sh

# Set permissions
RUN chmod +x /usr/local/bin/entrypoint.sh /usr/local/bin/healthcheck.sh && \
    chown ckpool:ckpool /etc/ckpool/ckpool.conf

# Expose ports
EXPOSE 3333 3334

# Add healthcheck
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD /usr/local/bin/healthcheck.sh

# Switch to ckpool user
USER ckpool

# Set working directory
WORKDIR /var/lib/ckpool

# Set entrypoint
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]