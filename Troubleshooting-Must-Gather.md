When opening an issue or case for IBM Metrics Operator or IBM Data Reporter Operator, please provide the diagnostics provided by the [must-gather.sh](https://github.com/redhat-marketplace/redhat-marketplace-operator/tree/develop/hack/must-gather.sh) script. 

If your product has installed IBM Metrics Operator or IBM Data Reporter Operator to a namespace other than the default of `ibm-software-central`, before running the must-gather.sh script, `export IMO_NAMESPACE=THE-INSTALLED-NAMESPACE`

The [must-gather.sh](https://github.com/redhat-marketplace/redhat-marketplace-operator/tree/develop/hack/must-gather.sh) script should be run as an OpenShift administrator with context to the cluster, it collects:
- K8s Object Data and logs for `IBM Metrics Operator` and `IBM Data Reporter Operator` by default from the `ibm-software-central` namespace
- K8s Object Data and logs for `IBM Licensing Service` from the `ibm-licensing` namespace
- K8s Object Data and logs or `OpenShift Monitoring` from the `openshift-monitoring` namespace
- K8s Object Data and logs or `OpenShift User Workload Monitoring` from the `openshift-user-workload-monitoring` namespace
- Active Monitoring targets list from OpenShift Monitoring
- Prometheus Data relating to `IBM Metrics Operator` and `IBM Licensing Service`

