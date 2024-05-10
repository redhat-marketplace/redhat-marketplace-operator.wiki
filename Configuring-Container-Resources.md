To configure the controller-manager resources, modify the Subscription Config 

https://github.com/operator-framework/operator-lifecycle-manager/blob/master/doc/design/subscription-config.md

---

To configure the component containers resources, modify the Subscription as follows

```
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: redhat-marketplace-operator
  namespace: openshift-redhat-marketplace
spec:
  channel: stable
  config:
    env:
    - name: CONFIG
      value: '{"resources":{"containers":{"metric-state":{"limits":{"memory":"1000Mi"}}}}}'
  installPlanApproval: Automatic
  name: redhat-marketplace-operator
  source: certified-operators
  sourceNamespace: openshift-marketplace
  startingCSV: redhat-marketplace-operator.v2.6.2
```
---

Customize `ibm-metrics-operator` Subscription as needed for containers
* metric-state
* rhm-data-service
* meter-report
* authcheck
* kube-rbac-proxy-1
* kube-rbac-proxy-2

Customize `redhat-marketplace-operator` Subscription as needed for containers
* watch-keeper
* rhm-remoteresource-controller
* authcheck

---
Multiple containers can be configured, ex:

`{"resources":{"containers":{"system":{"limits":{"cpu":"500m"}},"system2":{"limits":{"cpu":"1"}}}}}`