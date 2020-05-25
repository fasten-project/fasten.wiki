## Using GitHub packages to pull FASTEN images

1. Generate a GitHub personal access token (aka $GITHUB_TOKEN). You need to
   specify the `repo` and `read:packages` scopes

2. Try to login docker to the FASTEN pkg registry. Instructions from [here](https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages).

```bash
echo $GITHUB_TOKEN | docker login https://docker.pkg.github.com -u fasten --password-stdin

docker pull docker.pkg.github.com/fasten-project/fasten/fasten.server:latest

docker run docker.pkg.github.com/fasten-project/fasten/fasten.server:latest --help
```

If this works, we can then try configuring K8S manifests.

1. Create a Kubernetes secret with login credentials for the FASTEN Docker registry

```bash
kubectl create secret docker-registry fasten.docker.registry --namespace=fasten --docker-server=https://docker.pkg.github.com --docker-username=fasten --docker-password=$GITHUB_TOKEN
```

2. Create a simple deployment (`simple.yaml`) like the following

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fasten-server
spec:
  containers:
  - name: fasten-server
    image: docker.pkg.github.com/fasten-project/fasten/fasten.server:latest
  imagePullSecrets:
  - name: fasten.docker.registry
```

and apply it on the `fasten` namespace

```
kubectl apply --namespace=fasten -f simple.yaml
```

This will just run a pod and exit, but it demonstrates how to use the GitHub Package Registry in Kubernetes.