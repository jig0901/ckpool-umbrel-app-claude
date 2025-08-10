# CKPool Umbrel Community App Store

A high-performance Bitcoin mining pool server for Umbrel, built from the official [CKPool repository](https://bitbucket.org/ckolivas/ckpool).

## Features

- **High Performance**: Optimized stratum server handling thousands of concurrent miners
- **PostgreSQL Backend**: Robust database for mining statistics and user management  
- **Web Interface**: Monitor your pool via web dashboard on port 3334
- **Variable Difficulty**: Automatic difficulty adjustment for optimal mining
- **Comprehensive Logging**: Detailed logs for monitoring and debugging
- **Docker Optimized**: Multi-stage build for minimal image size
- **Health Monitoring**: Built-in health checks for reliability

## Quick Start

### 1. Create Community App Store

1. Use the [Umbrel Community App Store template](https://github.com/getumbrel/umbrel-community-app-store)
2. Click "Use this template" and create your repository
3. Clone your new repository locally

### 2. Set Up the App Store

```bash
git clone https://github.com/your-username/your-ckpool-store.git
cd your-ckpool-store

# Remove template app
rm -rf sparkles-hello-world

# Update umbrel-app-store.yml
cat > umbrel-app-store.yml << EOF
id: "ckpool-store"
name: "CKPool Mining App Store"
EOF
```

### 3. Add CKPool App

```bash
# Create app directory
mkdir ckpool-store-ckpool
cd ckpool-store-ckpool

# Copy all the files from this repository:
# - umbrel-app.yml
# - docker-compose.yml  
# - Dockerfile
# - ckpool.conf
# - entrypoint.sh
# - healthcheck.sh
```

### 4. Install on Umbrel

#### Option A: Web UI (Recommended)
1. Open your Umbrel dashboard
2. Go to App Store → Community App Stores
3. Add your repository URL: `https://github.com/your-username/your-ckpool-store`
4. Install "CKPool" from your community store

#### Option B: Manual Installation
```bash
# SSH to your Umbrel
ssh umbrel@umbrel.local

# Add app store
cd ~/umbrel/app-stores
git clone https://github.com/your-username/your-ckpool-store.git
sudo systemctl restart umbrel
```

## Configuration

After installation, configure your mining pool:

### 1. Bitcoin Node Connection
Edit `~/umbrel/app-data/ckpool-store-ckpool/config/ckpool.conf`:

```json
{
  "btcd": [
    {
      "url": "bitcoin:8332",
      "auth": "your-bitcoin-rpc-user",
      "pass": "your-bitcoin-rpc-password",
      "notify": true
    }
  ],
  "btcaddress": "your-bitcoin-address-here",
  // ... rest of config
}
```

### 2. Find Bitcoin RPC Credentials
```bash
# Check Bitcoin app configuration
cat ~/umbrel/app-data/bitcoin/bitcoin.conf | grep rpc
```

### 3. Pool Settings
- **btcaddress**: Your Bitcoin address for mining rewards
- **btcsig**: Pool signature for mined blocks  
- **mindiff/startdiff/maxdiff**: Difficulty settings
- **serverurl**: Server listening address (usually `0.0.0.0:3333`)

## Usage

1. **Web Interface**: Access at `http://umbrel.local:3334`
2. **Miner Connection**: Point miners to `umbrel.local:3333`
3. **Monitoring**: Check logs in Umbrel app management

## File Structure

```
ckpool-store-ckpool/
├── umbrel-app.yml       # App manifest
├── docker-compose.yml   # Service definition
├── Dockerfile          # Container build instructions
├── ckpool.conf         # CKPool configuration
├── entrypoint.sh       # Startup script
├── healthcheck.sh      # Health monitoring
└── README.md          # Documentation
```

## Ports

- **3333**: Stratum mining protocol
- **3334**: Web interface
- **5432**: PostgreSQL (internal only)

## Environment Variables

Managed automatically by Umbrel:
- `APP_DATA_DIR`: Persistent data directory
- `APP_CKPOOL_IP`: CKPool service IP
- `APP_CKPOOL_DB_IP`: Database service IP  
- `APP_CKPOOL_DB_PASSWORD`: Auto-generated DB password

## Persistent Data

- `/config`: CKPool configuration files
- `/logs`: Application and access logs
- `/data`: CKPool runtime data and sockets
- `/postgres`: Database files

## Troubleshooting

### Check Service Status
```bash
# View app logs
docker logs ckpool-store-ckpool_server_1

# Check database
docker logs ckpool-store-ckpool_db_1

# Test connectivity
telnet umbrel.local 3333
curl http://umbrel.local:3334
```

### Common Issues

1. **Connection Refused**: Check Bitcoin node configuration and credentials
2. **Database Errors**: Ensure PostgreSQL is healthy and accessible
3. **Port Conflicts**: Verify ports 3333/3334 aren't used by other services
4. **Build Failures**: Check Docker build logs for dependency issues

### Reset Configuration
```bash
# Stop app through Umbrel UI, then:
rm ~/umbrel/app-data/ckpool-store-ckpool/config/ckpool.conf
# Restart app to regenerate default config
```

## Security Notes

- Review firewall settings before exposing to internet
- Change default database passwords in production
- Monitor logs for suspicious activity
- Consider using SSL/TLS for external access

## Development

### Local Testing
```bash
# Build and test locally
docker-compose up --build

# Check health
docker-compose exec server /usr/local/bin/healthcheck.sh
```

### Contributing
1. Fork this repository
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## Support

- **CKPool Issues**: [Bitbucket Repository](https://bitbucket.org/ckolivas/ckpool/issues)
- **Umbrel Issues**: [Umbrel Community](https://community.umbrel.com)
- **App Store Issues**: Create an issue in your community app store repository

## License

CKPool is licensed under the GNU General Public License v3.0. See the [original repository](https://bitbucket.org/ckolivas/ckpool) for details.