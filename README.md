# k8s-deployment-example
Just an example project showing how to use kustomize to deploy a microservice application


# HowTo

Fire up a local kind cluster via

```shell
kind create cluster --image kindest/node:v1.36.1 --wait 5m --name k8s-deployment-example
```

Now deploy an example app like https://github.com/jonashackt/microservice-api-spring-boot using the it's config repository containing the needed Kubernetes Manifests (Service & Deployment): https://github.com/jonashackt/microservice-api-spring-boot-config and this local kustomization.yaml featuring a reference to config repository containing the k8s manifests for our app - pinned with the branch name (you can also use a SHA via `microservice-api-spring-boot-config//deployment?ref=abc123def4567890abc123def4567890abc123def4` or a git tag `microservice-api-spring-boot-config//deployment?ref=v1.2.0`)

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- https://github.com/jonashackt/microservice-api-spring-boot-config//deployment?ref=main
```

Apply it to our local kind cluster via:

```shell
kubectl apply -k deployment
```

This should deploy our Spring Boot app, which could be watched e.g. via [k9s](https://k9scli.io/) (definitely a tool you should install locally!):

![](docs/k9s-initial-deployment.png)

> Here are also some [kubectl CLI enhancements documented in this gist](https://gist.github.com/jonashackt/df283eb3f5ed587ee1f93cbcfc23be08), like `kubectx` to easily switch k8s contexts among others



# Use Istio with Gateway API

Install Gateway API CRDs, if not present (which is often not installed by default):

```shell
kubectl get crd gateways.gateway.networking.k8s.io &> /dev/null || \
  { kubectl kustomize "github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.5.1" | kubectl apply -f -; }
```

## Install Istio in kind:

```shell
# Install Istio Control CLI (see https://istio.io/latest/docs/setup/additional-setup/download-istio-release/ for your OS)
pamac install istio

# install Istio to your local kind cluster
istioctl install --set profile=minimal -y
```

## Configure Gateway API using Istio

```shell
# Create Istio namespace if not present
kubectl create namespace istio-ingress

# Deploy the Gateway (API) for Istio
kubectl apply -f istio-gateway.yaml

# Have a look at the deployed gateway (which shouldn't be programmed right now)
k get gateways -n istio-ingress

# Assign an external IP so that Istio Gateway should work (workaround without MetalLB etc)
kubectl port-forward -n istio-ingress svc/gateway-istio 8080:80
```

## Configure HttpRoute for application access of our Spring Boot application

```shell
kubectl apply -f deployment/httproute.yaml
```