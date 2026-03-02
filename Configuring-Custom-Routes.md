The IBM Metrics Operator and IBM Data Reporter Operator create default Routes for the data-service and data-reporter respectively, using reencrypt termination and the automatic host set by the OpenShift Ingress Operator. Each of these Routes can be customized or disabled as of v2.24.0.

### IBM Metrics Operator - MarketplaceConfig rhm-data-service Route

* To customize the `rhm-data-service` Route, configure the  `MarketplaceConfig` `spec.dataService.route.spec`
* To disable the `rhm-data-service` Route, configure the `MarketplaceConfig` `spec.dataService.route.disabled`
* **Note**: Deleting the `spec.dataService.route.spec` will not revert the Route host to the automatic host

```
apiVersion: marketplace.redhat.com/v1alpha1
kind: MarketplaceConfig
metadata:
  name: marketplaceconfig
  namespace: ibm-software-central
spec:
  dataService:
    route:
      disabled: false
      spec: 
        host: custom.domain
        to:
          kind: Service
          name: rhm-data-service
          weight: 100
        port:
          targetPort: grpc-web
        tls:
          termination: reencrypt
          insecureEdgeTerminationPolicy: Redirect
        wildcardPolicy: None
```


### IBM Data Reporter Operator - DataReporterConfig ibm-data-reporter Route

* To customize the `ibm-data-reporter` Route, configure the  `DataReporterConfig` `spec.route.spec`
* To disable the `ibm-data-reporter` Route, configure the `DataReporterConfig` `spec.route.disabled`
* **Note**: Deleting the `spec.dataService.route.spec` will not revert the Route host to the automatic host

```
apiVersion: marketplace.redhat.com/v1alpha1
kind: DataReporterConfig
metadata:
  name: datareporterconfig
  namespace: ibm-software-central
spec:
  route:
    disabled: false
    spec:
      host: custom.domain
      to:
        kind: Service
        name: ibm-data-reporter-operator-controller-manager-metrics-service
        weight: 100
      port:
        targetPort: 8443
      tls:
        termination: reencrypt
        insecureEdgeTerminationPolicy: Redirect
      wildcardPolicy: None
```