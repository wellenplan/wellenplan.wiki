# Development

This outlines the basic development workflow for Wellenplan.

Wellenplan heavily builds on [Directus](https://directus.io/),
so some familiarity with that is assumed.

## Setting up a Development Environment

### Clone the repository

```bash
git clone git@github.com:wellenplan/wellenplan.git
cd wellenplan
```

### Install dependencies

```bash
npm install
```

### Start development services

The development environment uses a containerized postgresql instance:

```bash
# if using docker
docker compose start -d db
# if using containerd/nerdctl
nerdctl compose up -d db
```

### Create the database

```bash
npm run bootstrap
```

### Run the development server

```bash
npm run start
```

## Working with the Development Environment

### Generate Migrations

After you made changes to the database schema, you can update the state file and generate migrations:

```bash
npm run automigrate -- <name>
```

### Loading Extensions in Development

During development you'll wwant to load the extension you're working on directly without having to install
it with npm and without reloading the server.

First, the extensions needs to be continuously built

```bash
cd directus-extension-<name>
npm run build -- --watch
```

Then, you can link to the extension in your wellenplan working copy:

```bash
cd wellenplan/src/extensions/<type>
ln -s ../../../../directus-extension-<name> <name>
```

You can now start the development server and it will reload it's extensions automatically when they change.

```bash
npm run start:dev
```

## Setting up a kind Environment

[kind](https://kind.sigs.k8s.io/) is used to work on the Wellenplan Helm chart and Kubernetes Deployment.

You can use it to spin up a local version of Kubernetes and deploy the full-stack in-cluster version of Wellenplan.

> This doc assumes that you are using [Ingress NGINX](https://kind.sigs.k8s.io/docs/user/ingress/#ingress-nginx) but there is no reason other solutions should not work.

1. Create a kind cluster that supports [Ingress](https://kind.sigs.k8s.io/docs/user/ingress/). 

```bash
cat <<EOF | kind create cluster --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  kubeadmConfigPatches:
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
EOF

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

2. Install Wellenplan from the local `charts` dir

```bash
helm upgrade \
  --install \
  --create-namespace \
  --namespace=wellenplan \
  --set=image.tag=latest \
   wellenplan charts/wellenplan/
```

You can add more `--set` parameters and rerun the command to reconfigure Wellenplan. More complex configs are best kept in a values file.

3. Configure Ingress

```yaml
# local.yaml
image:
  tag: latest

ingress:
  enabled: true
  hosts:
    - host: wellenplan.localhost
      paths:
        - path: /
          pathType: Prefix
```

Use `--values` to run Helm using the local values file:

```bash
helm upgrade \
  --install \
  --create-namespace \
  --namespace=wellenplan \
  --values=local.yaml \
   wellenplan charts/wellenplan/
```

4. Navigate to http://wellenplan.localhost after resetting your password to access the UI

```bash
kubectl exec deployment/wellenplan -- \
  npx directus users passwd \
    --email=admin@example.com \
    --password changeme
```