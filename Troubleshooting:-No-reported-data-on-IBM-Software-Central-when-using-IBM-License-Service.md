If the ibm-metrics-operator appears to be functioning, but reports and data are not present on IBM Software Central

- Check that the prerequisite retention policy of [User Workload Monitoring](https://docs.openshift.com/container-platform/latest/monitoring/enabling-monitoring-for-user-defined-projects.html) is set correctly
  - Default `retention` is `1d`, which is not sufficient to adequately generate daily reports
  - https://github.com/redhat-marketplace/redhat-marketplace-operator/tree/develop/v2#prerequisites