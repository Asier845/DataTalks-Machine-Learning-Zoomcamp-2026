Question 1 — local container schema
Run the container and q6_test.py. Report conversion_probability rounded to three decimal places. The grader accepts an absolute error of 0.005. 0.770

-------------------------------------------------------------------------------------------------------

Installing kubectl and kind
Install kubectl and kind using their official installation instructions if they are not already available. Record their versions in your notes. Version checks are setup diagnostics, not graded answers, because the client binaries are maintained independently of this homework.

Question 2 — environment check
Run:

kind --version
kubectl version --client

Record the output. Do not submit a version-specific multiple-choice answer.
kind version: 0.33.0

kubectl client version: v1.36.1

Kustomize version: v5.8.1

-------------------------------------------------------------------------------------------------------

Create a cluster
Use a named cluster so that the commands do not accidentally target an unrelated local cluster:

kind create cluster --name mlzoomcamp-2026
kubectl cluster-info --context kind-mlzoomcamp-2026

Question 3 — Kubernetes primitives
What is the smallest deployable computing unit that Kubernetes creates and manages?


Node

Pod ES ESTA

Deployment

Service

-------------------------------------------------------------------------------------------------------

Question 4 — default service type
List the services in the new cluster:

kubectl get services --context kind-mlzoomcamp-2026

What is the TYPE of the service named kubernetes?


NodePort

ClusterIP ES ESTA 

ExternalName

LoadBalancer
This is a property of the named kind cluster's default service, not of an external cloud provider.

-------------------------------------------------------------------------------------------------------

Question 5 — load the local image
Kind nodes cannot automatically see images in the host Docker daemon. Load the exact image into the named cluster:

kind load docker-image zoomcamp-model:2026-hw10 \
  --name mlzoomcamp-2026

Which command performs this operation?


kind create cluster

kind build node-image

kind load docker-image ES ESTA 

kubectl apply

-------------------------------------------------------------------------------------------------------

Question 6 — deploy the API
Apply the checked-in deployment:

kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl rollout status deployment/subscription --context kind-mlzoomcamp-2026
kubectl get pods --context kind-mlzoomcamp-2026

The deployment uses image zoomcamp-model:2026-hw10, listens on container port 9696, and has a readiness probe on /health.

What value is used for the container port?


80

8080

9000

9696 ES ESTA 

-------------------------------------------------------------------------------------------------------

Question 7 — expose the deployment
Apply the checked-in service:

kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl get service subscription --context kind-mlzoomcamp-2026

The service deliberately uses ClusterIP, which works on every kind install; we will access it with port forwarding rather than relying on a cloud LoadBalancer implementation.

Which selector value routes traffic to the deployment?


app: api

app: subscription ES ESTA 

app: lead-scoring

app: zoomcamp-model
Forward the service port and run the same client:

kubectl port-forward service/subscription 9696:80 \
  --context kind-mlzoomcamp-2026
python ../05-deployment/q6_test.py

The probability should match Question 1 within 0.005.

-------------------------------------------------------------------------------------------------------

Autoscaling
The supplied hpa.yaml uses the current autoscaling/v2 API and declares a fixed range of one to three replicas:

kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026

If the CPU target is unknown, the cluster needs a metrics-server installation and the HPA cannot yet make a scaling decision. This is an infrastructure status, not an answer to submit.

Question 8 — HPA configuration
What maxReplicas is declared in hpa.yaml?


1

2

3 ES ESTA 

4
This checks the version-controlled configuration instead of asking how many replicas happened to appear during an uncontrolled load test. As an optional experiment, run a loop that posts requests to the forwarded service and watch kubectl get hpa subscription-hpa --watch; the observed replica count is not graded. 

-------------------------------------------------------------------------------------------------------

Question 9
Describe one practical idea you took from this module.
One practical idea I learned from this module is how Kubernetes can manage containerized applications using Deployments, Services, and Horizontal Pod Autoscalers. I also learned how to use kind to create a local Kubernetes cluster and test an API deployment locally before deploying it to production.