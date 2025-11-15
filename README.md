# Redis

Unprivileged Redis container with persistent storage.

## Usage

```bash
# Start
docker-compose up -d

# Check status
docker-compose ps
docker-compose logs -f

# Connect
redis-cli
# or from another container
redis-cli -h redis -p 6379

# Stop
docker-compose down

# Remove data
docker-compose down -v
```

## Data

- Persisted in `redis_data` volume at `/data`
- AOF enabled for durability
- Survives container restarts

## Security

Add password (optional):
```yaml
command: >
  redis-server
  --appendonly yes
  --appendfsync everysec
  --requirepass YOUR_PASSWORD
```
