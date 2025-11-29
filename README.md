# docker-n8n-cloudflare

Docker Compose project that deploys n8n with PostgreSQL behind a Cloudflare Tunnel for secure remote access without exposing ports on the host machine.

## Features

- **n8n**: Workflow automation platform
- **PostgreSQL**: Robust database for storing workflow data (instead of SQLite)
- **Cloudflare Tunnel**: Secure access without port forwarding or firewall configuration
- **Persistent Storage**: n8n data and PostgreSQL database persist across container restarts
- **Internal Network**: All services communicate through a private Docker network
- **No Exposed Ports**: No direct IP/port access from the host machine

## Prerequisites

1. A Cloudflare account with a domain
2. Cloudflare Zero Trust account (free tier available)
3. Docker Swarm initialized (Portainer handles this automatically)
4. Portainer installed

## Setup Instructions

### 1. Create a Cloudflare Tunnel

1. Go to [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/)
2. Navigate to **Access** > **Tunnels**
3. Click **Create a tunnel**
4. Choose **Cloudflared** as the connector
5. Give your tunnel a name (e.g., "n8n-tunnel")
6. Copy the tunnel token that's generated
7. Configure a public hostname:
   - **Public hostname**: Your desired subdomain (e.g., `n8n.yourdomain.com`)
   - **Service type**: HTTP
   - **URL**: `n8n:5678` (the internal Docker service name and port)

### 2. Deploy with Portainer

1. In Portainer, go to **Stacks** > **Add stack**
2. Give your stack a **unique name** (e.g., `n8n-production`, `n8n-dev`, `n8n-test`)
   - This stack name will automatically prefix all volumes and networks
3. Choose **Git Repository**
4. Enter your repository URL
5. Set **Compose path** to: `n8n/docker-compose.yml` (if deploying from parent repo)
6. In the **Environment variables** section, add:
   ```
   TUNNEL_TOKEN=your_actual_tunnel_token_here
   POSTGRES_PASSWORD=generate_strong_password_here
   N8N_ENCRYPTION_KEY=generate_long_random_string_here
   WEBHOOK_URL=https://n8n.yourdomain.com/
   ```
7. Click **Deploy the stack**

**Note**: Portainer deploys stacks using Docker Swarm mode, which provides automatic service discovery and load balancing.

### 3. Generate Secure Keys

For production deployments, generate strong random keys:

```bash
# Generate encryption key (32+ characters recommended)
openssl rand -hex 32

# Generate PostgreSQL password
openssl rand -base64 32
```

### Multiple Stack Deployments

To deploy multiple instances from this repository:

1. Each Portainer stack **must** have a unique name
2. Each stack needs its own Cloudflare Tunnel token
3. Each stack should have unique database credentials and encryption keys
4. Examples:
   ```
   Stack Name: n8n-production
   TUNNEL_TOKEN=token_for_prod
   POSTGRES_PASSWORD=prod_db_password
   N8N_ENCRYPTION_KEY=prod_encryption_key
   WEBHOOK_URL=https://n8n-prod.yourdomain.com/
   
   Stack Name: n8n-development
   TUNNEL_TOKEN=token_for_dev
   POSTGRES_PASSWORD=dev_db_password
   N8N_ENCRYPTION_KEY=dev_encryption_key
   WEBHOOK_URL=https://n8n-dev.yourdomain.com/
   ```

Portainer automatically ensures each deployment has:
- Separate persistent volumes (prefixed with stack name)
- Isolated PostgreSQL databases
- Isolated overlay networks
- Independent service instances
- Complete isolation between deployments

### 4. First Login to n8n

When you first access n8n through your Cloudflare Tunnel URL:
1. You'll be prompted to create an owner account
2. Set a strong username and password
3. Configure your preferences

## Configuration

### Environment Variables

Set these in the Portainer stack interface:

**Required:**
- `TUNNEL_TOKEN`: Your Cloudflare Tunnel token
- `N8N_ENCRYPTION_KEY`: Strong random string for encrypting credentials (32+ characters)
- `WEBHOOK_URL`: Your n8n public URL (e.g., `https://n8n.yourdomain.com/`)

**Optional (with defaults):**
- `POSTGRES_USER`: Database username (default: `n8n`)
- `POSTGRES_PASSWORD`: Database password (default: auto-generated, **change for production!**)
- `POSTGRES_DB`: Database name (default: `n8n`)
- `GENERIC_TIMEZONE`: Timezone for n8n (default: `UTC`)

### Persistent Storage

Data is stored in Docker volumes:
- `postgres_data`: PostgreSQL database files
- `n8n_data`: n8n workflows, credentials, and settings

This data persists even when containers are updated or reset.

### Network Security

Each stack creates its own isolated overlay network (automatically prefixed by Portainer) configured with:
- No ports exposed to the host
- Internal communication between services within the same stack
- Outbound internet access allowed (for n8n to connect to external services)
- Complete isolation between different stack deployments
- Swarm-scoped networking for service discovery

## Useful Commands

### View logs (Docker Swarm)
```bash
# List services
docker service ls

# View service logs
docker service logs <stack_name>_n8n
docker service logs <stack_name>_postgres
docker service logs <stack_name>_cloudflared
```

### Scale services
```bash
# n8n should stay at 1 replica for stateful operations
docker service scale <stack_name>_n8n=1
```

### Update services
```bash
# Update to latest images
docker service update --image n8nio/n8n:latest <stack_name>_n8n
docker service update --image postgres:16-alpine <stack_name>_postgres
docker service update --image cloudflare/cloudflared:latest <stack_name>_cloudflared
```

### Backup PostgreSQL database
```bash
# Replace 'n8n-production' with your actual Portainer stack name
docker exec $(docker ps -q -f name=n8n-production_postgres) pg_dump -U n8n n8n > n8n-backup.sql
```

### Restore PostgreSQL database
```bash
# Replace 'n8n-production' with your actual Portainer stack name
cat n8n-backup.sql | docker exec -i $(docker ps -q -f name=n8n-production_postgres) psql -U n8n -d n8n
```

### Backup n8n data
```bash
# Replace 'n8n-production' with your actual Portainer stack name
docker run --rm -v n8n-production_n8n_data:/data -v $(pwd):/backup alpine tar czf /backup/n8n-data-backup.tar.gz -C /data .
```

### Restore n8n data
```bash
# Replace 'n8n-production' with your actual Portainer stack name
docker run --rm -v n8n-production_n8n_data:/data -v $(pwd):/backup alpine tar xzf /backup/n8n-data-backup.tar.gz -C /data
```

## Troubleshooting

### Service won't start
- Check logs: `docker service logs <stack_name>_n8n`
- Verify all required environment variables are set
- Ensure Cloudflare Tunnel is active in the dashboard
- Check service status: `docker service ps <stack_name>_n8n`

### Can't access n8n
- Verify the services are running: `docker service ls`
- Check Cloudflare Tunnel status in the Zero Trust dashboard
- Ensure public hostname is correctly configured to point to `n8n:5678`
- Check service tasks: `docker service ps <stack_name>_cloudflared`

### Database connection errors
- Check PostgreSQL is healthy: `docker service ps <stack_name>_postgres`
- Verify database credentials match in all environment variables
- Check PostgreSQL logs: `docker service logs <stack_name>_postgres`
- Ensure PostgreSQL healthcheck is passing

### n8n workflows not persisting
- Check volumes exist: `docker volume ls | grep <your_portainer_stack_name>`
- Verify volumes are mounted: Check in Portainer UI under the stack's volumes tab
- Volumes in Docker Swarm persist across service updates

### Managing Multiple Deployments
- List all volumes: `docker volume ls`
- Each stack's volumes will be named: `<portainer_stack_name>_postgres_data` and `<portainer_stack_name>_n8n_data`
- To remove a specific deployment's data: 
  ```bash
  docker volume rm <portainer_stack_name>_postgres_data
  docker volume rm <portainer_stack_name>_n8n_data
  ```
- List all networks: `docker network ls`
- Each stack's network will be named: `<portainer_stack_name>_internal_network`

## Security Notes

- HTTPS is automatically handled by Cloudflare
- No local ports are exposed
- Access is controlled through Cloudflare Zero Trust
- Database runs on internal network only
- Use strong encryption keys and database passwords
- Consider adding Cloudflare Access policies for additional authentication
- Keep all images updated regularly
- **IMPORTANT**: Change default passwords before production deployment!

## n8n vs Node-RED

This setup is similar to Node-RED but optimized for n8n:
- Uses PostgreSQL instead of SQLite for better performance and reliability
- Configured for n8n's webhook and execution requirements
- Includes n8n-specific environment variables
- Database credentials are configurable per deployment

## Additional Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Docker Guide](https://docs.n8n.io/hosting/installation/docker/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

## License

This project is licensed under the MIT License - see the [LICENSE](../LICENSE) file for details.

Free to use, modify, and fork by anyone!
