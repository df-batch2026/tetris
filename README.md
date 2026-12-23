# Tetris

A browser-based Tetris game. https://tetris-the-game-ebon.vercel.app/

## Requirements

- Node.js 20+ and npm (build machine only)
- nginx (on the server)

## Build

```bash
cd tetris
npm ci
npm run build      # outputs to tetris/dist/
```

## Deploy to Ubuntu (nginx)

One-time setup:

```bash
sudo apt update && sudo apt install -y nginx rsync
sudo mkdir -p /var/www/tetris
```

Create `/etc/nginx/sites-available/tetris`:

```nginx
server {
    listen 80 default_server;
    root /var/www/tetris;
    index index.html;
    location / { try_files $uri $uri/ /index.html; }
}
```

Enable it:

```bash
sudo ln -sf /etc/nginx/sites-available/tetris /etc/nginx/sites-enabled/tetris
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

Publish the build:

```bash
sudo rsync -a --delete tetris/dist/ /var/www/tetris/
```

Open `http://<server-ip>/`. To redeploy, pull, rebuild, and rsync again.

## Quick local test

```bash
cd tetris/dist && python3 -m http.server 8000
```

## Docker

Build and run the production container:

```bash
docker compose up --build
```

Open `http://localhost:8080/`. Stop it with `docker compose down`.

## Troubleshooting

- **403 or blank page:** check that `ls /var/www/tetris` shows `index.html`, then `sudo tail /var/log/nginx/error.log`.
- **Can't reach the server:** open port 80 (`sudo ufw allow 80` or your cloud security group).
- **Wrong output folder:** run `ls tetris` after a build and use that folder in the rsync command.


Please access it from vercel link below
Access this tetris on url https://tetris-the-game-ebon.vercel.app
