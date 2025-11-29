# usb-pusher-webapp

Overview of this folder:

- Dockerfile.web: Nginx image to serve static client files.
- docker-compose.yml: Compose services (web) configuration.
- azure-pipelines.yml: CI pipeline definition.
- client/:
  - index.html: Main web page served by Nginx.
  - nginx.conf: Nginx config for serving the client.



Notes:

- Nginx serves files from `/usr/share/nginx/html`.
- Update `client/index.html` and rebuild to see changes.