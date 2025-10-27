# Elevate Labs - DevOps Task 5

This repository contains the solution for Task 5: Build a Kubernetes Cluster Locally with Minikube.

## What I Did
1.  Installed Minikube and kubectl.
2.  Started a local Minikube cluster (`minikube start`).
3.  Wrote `deployment.yaml` to deploy 1 replica of NGINX.
4.  Wrote `service.yaml` to expose the deployment using a `NodePort`.
5.  Applied both YAML files using `kubectl apply`.
6.  Scaled the deployment to 3 replicas using `kubectl scale`.

## Deliverables
* `deployment.yaml`: The deployment manifest.
* `service.yaml`: The service manifest.
* `screenshots/`: A folder containing screenshots of:
    * `pods-and-services.png` (showing 1 pod and the service running)
    * `scaled-pods.png` (showing 3 pods running after scaling)