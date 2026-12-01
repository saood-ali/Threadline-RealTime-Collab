# Docker and Kubernetes

Docker Compose runs the full stack locally. Kubernetes runs the web app and API with an external MongoDB and the deployed Cloudflare Worker.

## Docker Compose

Stop any local `npm run dev` processes first because Compose uses the same ports. From the repository root, run:

```bash
npm run docker:up
```

| Service | Address or storage |
| --- | --- |
| Web | [localhost:3000](http://localhost:3000) |
| API | [localhost:4000/health](http://localhost:4000/health) |
| Local Worker | [localhost:8787/health](http://localhost:8787/health) |
| MongoDB | Internal service with the `mongo-data` volume |
| Redis | Internal cache with a 64 MB limit and eviction enabled |

Compose uses local development settings. Stop it with `npm run docker:down`. MongoDB data survives that command. To delete the local database as well, use `docker compose down --volumes`. [Compose file](../compose.yaml)

## Image contracts

The API reads its settings at startup. Pass secrets from the deployment environment. Next.js needs its public settings during the build. Set `THREADLINE_API_ORIGIN` to the API URL reachable from the web container. [Deployment settings](deployment.md)

### Why the realtime image is not Alpine

The local Worker image uses Debian slim because Wrangler starts a workerd binary that needs glibc. On Alpine the image could build, but the binary failed to start with `ENOENT`. CI now starts Compose and checks each service over HTTP. [Container incident](operations.md#incident-the-realtime-container-built-but-could-not-start)

## Kubernetes prerequisites

- An ingress controller and TLS for the public web and API hostnames. The manifests use ingress-nginx annotations.
- A managed MongoDB connection for the API and a deployed Cloudflare Worker for rooms.
- Metrics Server if you use the included CPU autoscalers. Configure TURN if users need media relays on restrictive networks.

The browser uses `/api/identity/*` on the web host. The Worker calls the public API hostname for event delivery.

## Prepare a cluster

1. Replace the placeholder hosts, origins, and image names in the [production overlay](../infra/kubernetes/overlays/production/). Use immutable image tags and push the images to a registry your cluster can pull from.
2. Build the web image with the public Worker URL and the in-cluster API address. Use `/api/identity` for browser API requests.

   ```bash
   docker build -f apps/api/Dockerfile -t ghcr.io/your-org/threadline-api:1.0.0 .
   docker build -f apps/web/Dockerfile \
     --build-arg THREADLINE_API_ORIGIN=http://threadline-api:4000 \
     --build-arg NEXT_PUBLIC_API_ORIGIN=/api/identity \
     --build-arg NEXT_PUBLIC_REALTIME_ORIGIN=https://your-worker.workers.dev \
     -t ghcr.io/your-org/threadline-web:1.0.0 .
   ```

3. Create `threadline-secrets` in the deployment namespace using your secret store. Include `MONGODB_URI`, `OIDC_PRIVATE_JWK`, `ROOM_TICKET_SECRET`, and `INTERNAL_INGEST_SECRET`. The supplied manifest also expects keys for `AUTH_DELIVERY_WEBHOOK` and `AUTH_DELIVERY_SECRET`, which can be empty when email delivery is disabled. `REDIS_URL` and `SENTRY_DSN` are optional. [API deployment manifest](../infra/kubernetes/base/api-deployment.yaml)
4. Set the Worker webhook to `https://<public-api-host>/v1/internal/room-events`. Match the Worker's `ROOM_TICKET_SECRET` and `PERSISTENCE_SECRET` to the corresponding API secrets. [Secret names](security.md#secrets-inventory)

## Validate and deploy

```bash
npm run k8s:validate
kubectl diff -k infra/kubernetes/overlays/production
kubectl apply -k infra/kubernetes/overlays/production
kubectl -n threadline-production rollout status deployment/threadline-api
kubectl -n threadline-production rollout status deployment/threadline-web
```

The base sets health probes, non-root containers, read-only filesystems, and availability and scaling settings. The development overlay uses one replica per service. [Health checks](operations.md#monitoring-and-health-checks)

## More than one cluster

Use the same public web origin, Cloudflare Worker, MongoDB, OIDC signing key, and shared secrets in every cluster. Point the Worker webhook at a public API gateway that can reach all clusters. Each web instance can still proxy browser requests to its local API service. The Cloudflare Durable Object coordinates the room across clusters.
