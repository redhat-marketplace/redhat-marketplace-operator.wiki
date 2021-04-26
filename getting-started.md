# Getting Started

Getting Started is designed to give you base level information about the project, and quickly get you up and running.
For an overview of the different components and their purpose, checkout [High Level Overview](high-level-overview.md).

---
## Table of Contents
- [Learning Topics](#learning-topics)
  - [Core Learning](#core-learning)
  - [Relative Learning](#relative-learning)
  - [Additional Resources](#additional-resources)
- [Setup](#setup)
  - [Prerequisites](#prerequisites)
  - [Setup-Steps](#setup-steps)
- [Building ](#building)
- [Testing](#testing)

---

## Learning Topics
New to golang? Operators? Kubernetes? Here is everything you need to know.

### Core learning
These are core skills that are always applicable, regardless of what aspect of the project you are working on.

- Git Flow
  - [Git Flow Tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- Golang
  - [Golang tour](https://tour.golang.org/welcome/1)
  - [Pointers](https://tour.golang.org/moretypes/1) (**Recommended**)
  - [Concurrency](https://tour.golang.org/concurrency/1) (**Recommended**)
  - [Channels](https://tour.golang.org/concurrency/2) (**Recommended**)
- Operators
  - [Read the intro blog ](https://coreos.com/blog/introducing-operators.html)
  - Walk through the [operator-sdk getting started](https://sdk.operatorframework.io/docs/building-operators/golang/quickstart/)
- Kubernetes
  - [Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
  - [Deploy a deploymentset](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

### Relative learning
These are additional skills that may or may not be applicable, depending on which aspect of the project you are working oon.

- Prometheus
  - [Getting started](https://prometheus.io/docs/prometheus/latest/getting_started/)
  - [Metric Types](https://prometheus.io/docs/concepts/metric_types/)
  - [Prometheus and Golang](https://prometheus.io/docs/guides/go-application/)
  - [Prometheus Operator](https://github.com/coreos/prometheus-operator/blob/master/Documentation/user-guides/getting-started.md) **Recommended**
- Razee
  - [Razee](https://github.com/razee-io/Razee/blob/master/README.md)
- OLM
  - [Understanding the OLM](https://docs.openshift.com/container-platform/4.4/operators/understanding_olm/olm-understanding-olm.html)

### Additional Resources
Some extra resources that could be useful.
- [Openshift Documentation](https://docs.openshift.com/)
- [Kubernetes Operators: Automating the Container Orchestration Platform](https://learning.oreilly.com/library/view/kubernetes-operators/9781492048039/)

---

## Setup

### Prerequisites

These are the required tools (and coding languages) to get the project up and running.
1. Install [golang](https://golang.org/doc/install)
1. Install [operator-sdk](https://github.com/operator-framework/operator-sdk)
1. Install [CRC](https://developers.redhat.com/products/codeready-containers) or log into an OpenShift cluster.
1. Install [skaffold](https://skaffold.dev/docs/install/).
1. Install [docker-for-mac](https://docs.docker.com/docker-for-mac/install) and set up buildx.
1. Create a [quay account](https://quay.io/repository/) or another alternative (docker, ibm, etc).

_Note:_ You can use minikube, but we'll need to install additional resources.

### Setup steps

1. Start your local kubernetes cluster. 

   For crc:
   ```sh
   # It's advised to create a new crc install with more cpu and more memory. 
   # This gives crc 8 cpu and 12288 MB of ram. (Suggested to use 12288 MB for Prometheus).
   # Small crc clusters are hard to work with and if your computer can handle it, run with these settings

   crc start -c 8 -m 12288
   
   # At this point you will be asked to input your secret.
   # Secret available on: https://cloud.redhat.com/openshift/install/crc/installer-provisioned
   <paste_secret>

   # After setup is complete, ensure commands are available using eval().
   eval $(crc oc-env)

   # Login to your local kubernetes cluster.
   # This information is available on terminal
   # after the 'crc start' command was completed.
    oc login -u kubeadmin -p <your_login_info> <your_cluster_info>
    
    # Optional: to enable Monitoring/Prometheus, refer to your version of CRC: https://access.redhat.com/documentation/en-us/red_hat_codeready_containers/1.12/html/getting_started_guide/administrative-tasks_gsg#starting-monitoring-alerting-telemetry_gsg
   ```

1. Create a docker Setup with a private registry on Openshift CRC or use quay.io. Creating a [quay.io](https://quay.io) account is the easiest
   registry to start development.

1. Add your registry url to a local .env file. And source it. Some tools will do
   the sourcing automatically for you.

   ```sh
   export IMAGE_REGISTRY=quay.io/${QUAY_USER}
   ```

1. Set up [docker buildx](https://docs.docker.com/buildx/working-with-buildx/#set-buildx-as-the-default-builder).

1. Build and push your images for the operator.

    ```sh
    make docker-build
    ```

1. Log in to your quay account and make the repositories created by the push public.

1. You are now ready to run the skaffold build tool.

   ```sh
   make skaffold-dev
   ```

---

## Building

   ```sh
   # Builds the executable and packages the docker image
   make docker-build
   ```

   ```s
   export TAG=${VERSION}
   # Builds the executable and packages the docker image using the TAG
   make docker-build

   # Builds bundle using the TAG for the related images
   make bundle-stable

   export VERSION="${VERSION}"
   # Builds the operator bundle using the VERSION
   make bundle-build

   # Deploys the bundle (pushes it)
   make bundle-deploy 

   # Make an operator index using the bundle and pushes it (can be deployed as a catalogsource)
   make bundle-dev-index-multiarch
   ```

---

## Testing

Testing has been simplified thanks to the Makefile.

```sh
# Run unit tests
make test

# Run end to end - uses your current kubectl context
# end to end will run the controller and test to make sure it installed correctly
# NOTE: Requires a secret to be available in the root folder called redhat-marketplace-pull-secret.env for regsitration.
make test-ci-int 
```
