# Monitoring Stack (Grafana + Loki + Promtail)

A complete monitoring stack for Docker containers on EC2, featuring:
- **Grafana**: Visualization and dashboards
- **Loki**: Log aggregation
- **Promtail**: Log collection from Docker containers

## Prerequisites

- Docker and Docker Compose installed on your EC2 instance
- Sufficient permissions to access Docker socket

## Quick Start

1. **Clone or upload this repository to your EC2 instance**

2. **Configure Grafana password (optional)**
   ```bash
   # Edit .env file to set your password
   nano .env
   ```

3. **Start the stack**
   ```bash
   docker-compose up -d
   ```

4. **Access Grafana**
   - URL: `http://<your-ec2-ip>:3000`
   - Default username: `admin`
   - Default password: `admin` (or what you set in `.env`)

## Services

| Service | Port | Description |
|---------|------|-------------|
| Grafana | 3000 | Web UI for dashboards and visualization |
| Loki | 3100 | Log aggregation API |
| Promtail | - | Log collector (internal only) |

## Configuration

### Loki Configuration
Edit `configs/loki-config.yaml` to customize:
- Retention period (default: 168h / 7 days)
- Storage settings
- Query limits

### Promtail Configuration
Edit `configs/promtail-config.yaml` to customize:
- Log collection sources
- Label extraction rules
- Filtering rules

## Setting up Grafana

1. Log in to Grafana at `http://<your-ec2-ip>:3000`
2. Add Loki as a data source:
   - Go to **Configuration** → **Data Sources**
   - Click **Add data source**
   - Select **Loki**
   - Set URL to: `http://loki:3100`
   - Click **Save & Test**

3. Create dashboards or import existing ones

## Viewing Logs

1. In Grafana, go to **Explore**
2. Select **Loki** as the data source
3. Use LogQL queries to search logs:
   ```logql
   {container="monitoring-grafana"}
   ```

## Useful Commands

```bash
# Start the stack
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the stack
docker-compose down

# Stop and remove volumes (WARNING: deletes all data)
docker-compose down -v

# Restart a specific service
docker-compose restart grafana
```

## Security Considerations

⚠️ **Important for Production:**

1. **Change the default Grafana password** in `.env`
2. **Configure EC2 Security Groups** to restrict access to ports 3000 and 3100
3. **Enable HTTPS** using a reverse proxy (nginx, Traefik, etc.)
4. **Set up authentication** for Loki if exposing it externally

## Troubleshooting

### Logs not appearing in Grafana
- Check Promtail is running: `docker-compose ps`
- View Promtail logs: `docker-compose logs promtail`
- Verify Loki is accessible: `curl http://localhost:3100/ready`

### Permission errors
- Ensure Docker socket is accessible
- Check volume permissions for Loki data directory

### Container won't start
- Check logs: `docker-compose logs <service-name>`
- Verify config files are valid YAML
- Ensure ports are not already in use

## Data Retention

By default, logs are retained for **7 days** (168 hours). To change this:
1. Edit `configs/loki-config.yaml`
2. Modify `limits_config.retention_period`
3. Restart Loki: `docker-compose restart loki`

## Backup

To backup your data:
```bash
# Backup Grafana dashboards and settings
docker-compose exec grafana tar czf /var/lib/grafana/backup.tar.gz /var/lib/grafana

# Copy to host
docker cp monitoring-grafana:/var/lib/grafana/backup.tar.gz ./grafana-backup.tar.gz
```

## License

This configuration is provided as-is for monitoring Docker containers.
