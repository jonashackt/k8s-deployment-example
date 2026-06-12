# k8s-deployment-example
Example project showing how to install & configure Istio using the Kubernetes Gateway API to deploy and access a containerized Spring Boot application using HttpRoute and a local kind cluster


# Prerequisites

* [kind](https://kind.sigs.k8s.io/) - Kubernetes in Docker 
* [k9s](https://k9scli.io/) - definitely a tool you should install locally
* Here are also some [kubectl CLI enhancements documented in this gist](https://gist.github.com/jonashackt/df283eb3f5ed587ee1f93cbcfc23be08), like `kubectx` to easily switch k8s contexts among others


# HowTo

Fire up a local kind with a control-plane and separate worker node cluster via

```shell
kind create cluster --image kindest/node:v1.36.1 --wait 5m --name k8s-deployment-example --config kind-cluster-config.yaml

# show nodes config
kubectl get nodes -o wide
```

The [kind-cluster-config.yaml](kind-cluster-config.yaml) we use here looks like this:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
  extraPortMappings:
  - containerPort: 31000
    hostPort: 8180
    listenAddress: "127.0.0.1"
    protocol: TCP
```

We define a control-plane and separate worker node - and the latter has a `extraPortMappings` configuration, where we define the `hostPort` to be 8180, which will let us access our Spring Boot App later (without the need to install a separate external LoadBalancer for kind - like [MetalLB](https://medium.com/@tylerauerbeck/metallb-and-kind-loads-balanced-locally-1992d60111d8) or [Cloud Provider KIND](https://kind.sigs.k8s.io/docs/user/loadbalancer/)).


## Install Gateway API CRDs

Install Gateway API CRDs, if not present (which is often not installed by default - and also not part of standard kind):

```shell
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.1/standard-install.yaml

```


## Install Istio in kind:

See https://istio.io/latest/docs/setup/additional-setup/download-istio-release/ for your OS:

```shell
# Install Istio Control CLI 
pamac install istio

# install Istio to your local kind cluster
istioctl install --set profile=minimal -y
```


## Configure Gateway API using Istio

```shell
# Create Istio namespace if not present
kubectl create namespace istio-ingress

# Deploy the Gateway (API) for Istio
kubectl apply -f cluster-setup/istio-gateway.yaml

# Have a look at the deployed gateway (which shouldn't be programmed right now)
kubectl get gateways -n istio-ingress
```


## Configure Istio Gateway Service/LoadBalancer to use kind-Port(s)

Since we want to be able to access our Spring Boot app later, we need to change the random ports in the Istio Gateway Service:

```shell
# The node ports of the Istio Service should be randomly assigned
kubectl -n istio-ingress get svc

# Edit Gateway port to use the kind `containerPort: 31000` definition from kind-cluster-config.yaml, which maps than to 8010
kubectl -n istio-ingress edit svc/gateway-istio
```

Or via k9s:

![](docs/k9s-istio-gateway-service.png)

![](docs/istio-gateway-service-port-change.png)

The 31000 port is defined in the `containerPort` definition in our [kind-cluster-config.yaml](kind-cluster-config.yaml), which will than map to `hostPort` 8180 - this way we will be able to access our Spring Boot App, which we'll deploy in a second.


## Deploy Spring Boot app through Service & Deployment

Now deploy an example app like https://github.com/jonashackt/microservice-api-spring-boot using it's config repository containing the needed Kubernetes Manifests (Service & Deployment): https://github.com/jonashackt/microservice-api-spring-boot-config and this local [deployment/kustomization.yaml](deployment/kustomization.yaml) featuring a reference to config repository containing the k8s manifests for our app - pinned with the branch name (you can also use a SHA via `microservice-api-spring-boot-config//deployment?ref=abc123def4567890abc123def4567890abc123def4` or a git tag `microservice-api-spring-boot-config//deployment?ref=v1.2.0`)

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

This should deploy our Spring Boot app, which could be watched e.g. via k9s:

![](docs/k9s-initial-deployment.png)



## Configure HttpRoute for application access of our Spring Boot application

Since we now deployed the Istio Gateway as a API frontend and our Spring Boot App as the backend, we need to configure the Gateway to know, where to route incoming traffic. Therefore we use a `HttpRoute` defined in [deployment/microservice-api-spring-boot-httproute.yaml](deployment/microservice-api-spring-boot-httproute.yaml):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: microservice-api-spring-boot-http
  namespace: default
spec:
  parentRefs:
  - name: gateway
    namespace: istio-ingress
  hostnames: ["127.0.0.1"]  # <-- without hostname the service would not be accessible
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /api  # <-- This will map our Spring Boot App's @RequestMapping("/api")
    backendRefs:
    - name: microservice-api-spring-boot
      port: 80
```

> If you want to know more about the different matchers in a HttpRoute, have a look [at this post](https://oneuptime.com/blog/post/2026-02-24-how-to-configure-httproute-with-istio-gateway-api/view)

Apply it to our kind cluster:

```shell
kubectl apply -f deployment/microservice-api-spring-boot-httproute.yaml
```

> Normally, the HttpRoute should be part of the config repo like https://github.com/jonashackt/microservice-api-spring-boot-config, since it's application specific (I just placed it in this repo for demo purposes, since the config repo is used for other Ingress setups (like Traefik) also)

```shell
# Run the following and have a look, if the Status contains a "Route was valid" message
kubectl describe httproute microservice-api-spring-boot-http

# if this is the case, everything should be prepared to access your app
```

Finally access your Spring Boot App in your Browser or via curl:

http://127.0.0.1:8180/api

![](docs/spring-boot-app-access-locally.png)

Using the defined endpoint `api/hello` should give us an successful response:

![](docs/spring-boot-app-successful-response.png)


## Links

https://gist.github.com/jonashackt/df283eb3f5ed587ee1f93cbcfc23be08

https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/

https://istio.io/latest/docs/reference/config/networking/gateway/

https://oneuptime.com/blog/post/2026-02-24-how-to-understand-istios-gateway-vs-kubernetes-gateway-api/view

https://oneuptime.com/blog/post/2026-02-24-how-to-configure-httproute-with-istio-gateway-api/view

https://oneuptime.com/blog/post/2026-02-20-metallb-kind-local-development/view

https://oneuptime.com/blog/post/2026-02-09-kustomize-remote-bases-git/view