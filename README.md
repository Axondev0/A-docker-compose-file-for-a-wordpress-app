# WordPress Docker App

A WordPress setup using Docker Compose with MySQL database.

## Quick Start

```bash
docker-compose up -d
```

Access WordPress at `http://localhost:8080`

## Services

- **WordPress**: Port 8080
- **MySQL**: Internal service `db`

## Credentials

| Service | User | Password |
|---------|------|----------|
| MySQL Root | root | rootpassword |
| MySQL | wpuser | wppassword |
| Database | wordpress | - |

## Commands

- Start: `docker-compose up -d`
- Stop: `docker-compose down`
- Logs: `docker-compose logs`

## Notes

- Services auto-restart on failure
- WordPress depends on MySQL service
