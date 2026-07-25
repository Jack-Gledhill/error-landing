# Traefik Error Landing Page

This is a [SvelteKit](https://svelte.dev) project I built to act as a custom error landing page for the [Traefik](https://traefik.io) reverse proxy in my homelab.
The project is statically built and served by [Nginx](https://nginx.org) in a Docker container, which is then ran in my Kubernetes cluster and automatically discovered by Traefik.
I use the [Errors](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/errorpages) middleware to redirect various HTTP error codes to this landing page, which is then displayed to the user.