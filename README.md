# Configure Monitoring for Own Application

## Technologies used
Prometheus, Kubernetes, Node.js, Grafana, Docker, Docker Hub

## Project Description
- Configure a Node.js application to collect and expose metrics with the Prometheus client library
- Deploy the Node.js application, which has a metrics endpoint, into a Kubernetes cluster
- Configure Prometheus to scrape the exposed metrics and visualize them in a Grafana dashboard

---

## 1. Expose metrics in the Node.js application

The application is a simple Express web server ([app/server.js](app/server.js)) that shows a list of team members and the projects they are working on. It uses the [prom-client](https://github.com/siimon/prom-client) library to collect default Node.js metrics, plus two custom metrics:

- `http_request_operations_total`: a counter of the total number of HTTP requests
- `http_request_duration_seconds`: a histogram of request durations

All metrics are exposed in Prometheus format on the `/metrics` endpoint, port `3000`.

![Application running on localhost:3000](images/application.png)
*The application running on `localhost:3000`*

## 2. Build the Docker image and push it to Docker Hub

The [Dockerfile](Dockerfile) packages the application on a `node:20-alpine` base image. The image is built and tagged for a private Docker Hub repository:

```bash
docker build -t simonknudsen7/demo-app:nodeapp .
```

![Docker build](images/build%20image.png)
*Building the image locally*

The image is then pushed to Docker Hub:

```bash
docker push simonknudsen7/demo-app:nodeapp
```

![Docker push](images/docker%20push.png)
*Pushing the image to Docker Hub*

![Image in Docker Hub](images/docker%20image%20dockerhub.png)
*The `nodeapp` tag in the private `demo-app` repository on Docker Hub*

> **Note:** The Kubernetes nodes (AWS EKS) run on `amd64`, while the image was first built on an Apple Silicon Mac (`arm64`). To make the image runnable in the cluster, build it for the right platform:
> ```bash
> docker buildx build --platform linux/amd64 -t simonknudsen7/demo-app:nodeapp --push .
> ```

## 3. Deploy the application into the Kubernetes cluster

[k8s-config.yaml](k8s-config.yaml) contains three components:

- **Deployment**: runs the `nodeapp` container and pulls the private image with the `my-registry-key` secret
- **Service**: a `ClusterIP` service exposing port `3000` under the port name `service`
- **ServiceMonitor**: tells the Prometheus Operator to scrape the `/metrics` endpoint of the service. The `release: monitoring` label lets the Prometheus instance installed with the `kube-prometheus-stack` Helm chart pick it up.

```bash
kubectl apply -f k8s-config.yaml
```

![Configuration file applied](images/configuration%20file%20applied.png)
*Deployment, Service and ServiceMonitor created*

![Node app pod in the cluster](images/node%20app%20running%20in%20cluster.png)
*The `nodeapp` pod in the cluster. Here it is still in `ImagePullBackOff` because of the `arm64`/`amd64` platform mismatch described above. After rebuilding for `linux/amd64`, the pod ran successfully.*

![Services for nodeapp](images/services%20for%20nodeapp.png)
*The `nodeapp` ClusterIP service on port `3000`*

## 4. Verify that Prometheus scrapes the application

In the Prometheus UI under **Status → Target health**, the `serviceMonitor/default/monitoring-node-app/0` target shows the pod's `/metrics` endpoint in the `UP` state.

![Prometheus target is up](images/prometheus%20monitoring%20target%20is%20up.png)
*Prometheus successfully scraping the Node.js application*

## 5. Visualize the metrics in Grafana

A custom Grafana dashboard, **Nodeapp Telemetry**, has a **Requests Per Second** panel built from the `http_request_operations_total` counter. Sending requests to the application makes the graph rise.

![Custom Grafana dashboard](images/custom%20grafana%20dashboard.png)
*Requests per second for the `nodeapp` pod in the custom Grafana dashboard*

---

## Running locally

To access the application running in the cluster on `localhost:3000`:

```bash
kubectl port-forward service/nodeapp 3000:3000
```
