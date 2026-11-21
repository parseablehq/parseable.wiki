## Prerequisites

* Podman (v4.4+ with Quadlet support) and systemd installed.
* Your valid Parseable Enterprise license files: parseable_license.json and parseable_license.sig.
* Available host ports: 8000, 8010–8012, and 8020–8022.

## Step 1: Prepare the Quadlet directory & license files

Create the rootless systemd Quadlet directory and copy your license files into it:

```
bash
mkdir -p ~/.config/containers/systemd
cp /path/to/parseable_license.json ~/.config/containers/systemd/
cp /path/to/parseable_license.sig ~/.config/containers/systemd/
```

## Step 2: Configure environment secrets

Create the env file and replace every `CHANGE_ME` placeholder with strong, unique passwords/secrets:

```bash
cat << 'EOF' > ~/.config/containers/systemd/env
# Parseable UI / API login
P_USERNAME=admin
P_PASSWORD=CHANGE_ME

# Shared secret between Prism, query, and ingest nodes (use a long random string)
P_CLUSTER_SECRET=CHANGE_ME

# Object store (SeaweedFS) credentials used by Parseable
S3_ACCESS_KEY=parseable
S3_SECRET_KEY=CHANGE_ME

# SeaweedFS admin password
SEAWEED_ADMIN_PASSWORD=CHANGE_ME
EOF

chmod 600 ~/.config/containers/systemd/env
```

Note: Open ~/.config/containers/systemd/env in your editor and update all CHANGE_ME values before proceeding.

## Step 3: Prepare Quadlet unit files

Move the unit files to the quadlet directory.

```bash
## Setup all the volumes
cp /path/to/ingest-staging.volume ~/.config/containers/systemd/ingest-staging.volume
cp /path/to/query-hot-tier.volume ~/.config/containers/systemd/query-hot-tier.volume
cp /path/to/seaweedfs-data.volume ~/.config/containers/systemd/seaweedfs-data.volume

## Setup internal network
cp /path/to/parseable-internal.network ~/.config/containers/systemd/parseable-internal.network

## Setup SeaweedFS 
cp /path/to/seaweedfs.container ~/.config/containers/systemd/seaweedfs.container

## Setup Parseable
cp /path/to/parseable-prism.container ~/.config/containers/systemd/parseable-prism.container
cp /path/to/parseable-ingest-one.container ~/.config/containers/systemd/parseable-ingest-one.container
cp /path/to/parseable-query-one.container ~/.config/containers/systemd/parseable-query-one.container

```

## Step 4: Pre pull images

Download the images beforehand so systemd does not appear stuck while pulling large layers:

```bash
podman pull docker.io/chrislusf/seaweedfs:4.52
podman pull quay.io/parseablehq/parseable-enterprise:v3.2.7
```

## Step 5: Start the Services

Important: Do not run systemctl --user enable on Quadlet units—they are automatically enabled on boot via the [Install] section when generated.

Reload systemd to generate the service files:

```bash
systemctl --user daemon-reload
```

Start the services (SeaweedFS will initialize first, followed by Prism, Ingest, and Query):

```bash
systemctl --user start seaweedfs.service parseable-prism.service parseable-ingest-one.service parseable-query-one.service
```

```bash
loginctl enable-linger "$USER"
```

## Step 6: Verify the deployment

Confirm all four containers are running and report (healthy):

```bash
podman ps
```

Parseable Prism UI: http://localhost:8000/
Ingest Endpoint: http://localhost:8020/
Query Endpoint: http://localhost:8010/

## Common troubleshooting & management commands

* View logs: `journalctl --user -u parseable-prism.service -f`
* Restart a node: `systemctl --user restart parseable-ingest-one.service`
* Stop the stack: `systemctl --user stop parseable-ingest-one.service parseable-query-one.service parseable-prism.service seaweedfs.service`