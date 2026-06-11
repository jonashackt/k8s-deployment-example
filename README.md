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