When opening an issue or case for IBM Metrics Operator or IBM Data Reporter Operator, please provide the diagnostics provided by the [must-gather.sh](https://github.com/redhat-marketplace/redhat-marketplace-operator/tree/develop/hack/must-gather.sh) script. 

The [must-gather.sh](https://github.com/redhat-marketplace/redhat-marketplace-operator/tree/develop/hack/must-gather.sh) script should be run as an OpenShift administrator with context to the cluster, it collects:
- K8s Object Data and logs for `IBM Metrics Operator` and `IBM Data Reporter Operator` from the `ibm-software-central` namespace
- K8s Object Data and logs for `IBM Licensing Service` from the `ibm-licensing` namespace
- K8s Object Data and logs or `OpenShift Monitoring` from the `openshift-monitoring` namespace
- K8s Object Data and logs or `OpenShift User Workload Monitoring` from the `openshift-user-workload-monitoring` namespace
- Active Monitoring targets list from OpenShift Monitoring
- Prometheus Data relating to `IBM Metrics Operator` and `IBM Licensing Service`

