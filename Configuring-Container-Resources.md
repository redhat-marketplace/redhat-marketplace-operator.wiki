To configure a containers resources, modify the Subscription as follows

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

Multiple containers can be configured, ex:

`{"resources":{"containers":{"system":{"limits":{"cpu":"500m"}},"system2":{"limits":{"cpu":"1"}}}}}`