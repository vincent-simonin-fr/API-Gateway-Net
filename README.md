# YARP API Gateway Sample

Example showing how to use the YARP reverse proxy as a gateway for 2 APIs ("microservices").

You can access the gateway on this address: `https://localhost:7135`

And the services are available on:
- `Users.Api` - `https://localhost:5201`
- `Products.Api` - `https://localhost:5101`

## Launch with Podman
```bash
podman compose up
```

## Debug from gatewai container

Build image gateway as root

```bash
docker exec -it yarp-gateway sh
apt update && apt install -y curl
curl http://products-svc:80/products
```

## Certificate for gateway https

https://learn.microsoft.com/en-us/aspnet/core/security/docker-compose-https?view=aspnetcore-10.0

```bash
mkdir -p certs
or
mkdir certs
chmod 700 certs

dotnet dev-certs https -ep certs/yarp.pfx -p password123

dotnet dev-certs https --trust
```