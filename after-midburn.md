# After Midburn

## Cleanup

Make the static site exports as described below, then stop the server.

Take a snapshot of the server, release static IPs, and delete the server.

Delete all snapshots.

Delete backups from google cloud storage, leave only the latest backup.

## Static Site Exports

The apps have export button which exports a zip file of the app

Run the following commands for initial setup of the infra:

```
gcloud auth login
gcloud config set project midburn-habak
gcloud services enable run.googleapis.com artifactregistry.googleapis.com iap.googleapis.com
gcloud artifacts repositories create midburn-habak --repository-format=docker --location=europe-west1
```

Add the following Dockerfile to each site export:

```
FROM caddy:2-alpine
WORKDIR /srv/snapshot
COPY . .
EXPOSE 8080
CMD ["sh", "-c", "exec caddy file-server --root /srv/snapshot --listen 0.0.0.0:${PORT:-8080}"]
```

From the snapshot root, build, push and deploy the image:

```
YEAR=2026
APP_NAME=ops-log  # / talkies / ai
IMAGE=europe-west1-docker.pkg.dev/midburn-habak/midburn-habak/${APP_NAME}-snapshot:${YEAR}

gcloud auth configure-docker "europe-west1-docker.pkg.dev"
docker build -t $IMAGE .
docker push $IMAGE
gcloud run deploy midburn-habak-${APP_NAME}-snapshot --image=$IMAGE \
    --region=europe-west1 --port=8080 --min=0 --no-allow-unauthenticated \
    --iap
```

Manage access from cloud console in 2 places:

1. https://console.cloud.google.com/security/iap?tab=applications&project=midburn-habak add users on the parent level for cloud run services, give them the "IAP Secured Web App User" role
2. https://console.cloud.google.com/auth/audience?project=midburn-habak - add as test users
