# AI Agent Instructions for usb-pusher-webapp

## Big Picture
- **Purpose:** Serve a static WebSocket client via Nginx to connect to a backend "USB pusher" WebSocket service.
- **Components:**
	- `client/index.html`: Single-page app with vanilla JS for WebSocket connect, log, ping/pong handling.
	- `client/nginx.conf`: Minimal Nginx config serving `index.html` and handling SPA routing via `try_files`.
	- `docker-compose.yml`: Two services — `usb-pusher` (backend, port `8081`) and `usb-pusher-web` (Nginx serving the client on host `8082`).
	- `Dockerfile.web`: Nginx image that copies `index.html` and `nginx.conf` into proper paths.
	- `azure-pipelines.yml`: CI/CD building the web container and deploying to Azure Web App for Containers using ACR.
	- `README.md`: Brief overview and notes about Nginx root path.

## Data Flow & Integration
- **Client → Backend:** `index.html` opens a WebSocket to a configurable URL from input field; default points to `dev.ahmethamdisen.com` (`ws://` or `wss://` based on protocol).
- **Messages:** Handles `initial_snapshot`, `packet`, `pong`; sends a sample `ping` on connect.
- **Docker Compose:** Backend exposed on `8081`; web client served on `8082`. Nginx maps `/usr/share/nginx/html/index.html` and `/etc/nginx/nginx.conf` via bind mounts.
- **Azure Pipeline:** Builds `Dockerfile.web` and pushes image to `$(ACR_LOGIN_SERVER)/$(IMAGE_REPOSITORY):$(IMAGE_TAG)`; then deploys to `$(WEBAPP_NAME)`.

## Developer Workflows
- **Local dev (compose):**
	- Start services:
		- Windows PowerShell:
			```powershell
			docker compose up -d
			```
	- Open client: `http://localhost:8082` and set WebSocket URL if not using the default.

- **Build web image (manual):**
	```powershell
	docker build -f Dockerfile.web -t usb-pusher-web:latest .
	docker run -p 8082:80 usb-pusher-web:latest
	```

- **CI/CD (Azure DevOps):**
	- Update variables in `azure-pipelines.yml`:
		- `ACR_LOGIN_SERVER`, `IMAGE_REPOSITORY`, `IMAGE_TAG`, `WEBAPP_NAME`
		- Service connections: `acr-connection`, `azure-subscription-connection`
	- Pipeline stages: `BuildAndPushImage` → `DeployToWebApp`.

## Conventions & Patterns
- **Static client only:** No build tools; plain HTML/CSS/JS. Changes require copying updated `client/index.html` into Nginx image or bind mount.
- **Nginx SPA routing:** `location / { try_files $uri /index.html; }` ensures client-side routing works.
- **Config paths:**
	- HTML root: `/usr/share/nginx/html`
	- Nginx conf: `/etc/nginx/nginx.conf`
- **Ports:** Web `80` inside container → host `8082` via compose; backend at `8081`.

## File References
- `client/index.html`: WebSocket logic, default URL selection, logging UI.
- `client/nginx.conf`: Minimal server, SPA fallback.
- `Dockerfile.web`: Copies `index.html` and `nginx.conf` into Nginx.
- `docker-compose.yml`: Defines services, env vars (`PACKETS_PER_SECOND`, `LOG_LEVEL`, etc.) for backend.
- `azure-pipelines.yml`: Docker build/push/deploy tasks; relies on preconfigured Azure service connections.
- `README.md`: Highlights Nginx document root and rebuild note.

## Examples
- **Adjust default WebSocket URL:** Edit `client/index.html` `defaultWsUrl` to match your environment (e.g., `ws://localhost:8081`).
- **Serve additional assets:** Add files under `client/` and update `Dockerfile.web` to copy them (or mount the folder in compose).

## Gotchas
- Ensure the backend WebSocket endpoint is accessible from the client environment; default domain may not be reachable locally.
- When deploying to Azure Web App for Containers, confirm ACR image pull permissions and correct registry `loginServer`.

---
If any workflow details are unclear (e.g., backend contract or Azure connections), tell me what environment you target and I’ll refine these instructions.