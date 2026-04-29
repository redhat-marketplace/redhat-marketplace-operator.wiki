The log message in the pod/rhm-data-service by container/kube-rbac-proxy `http: TLS handshake error` results from TCP probes configured on the StatefulSet as well as by the OpenShift router haproxy.

This is expected and explained in: https://bugzilla.redhat.com/show_bug.cgi?id=2111670#:~:text=Comment%201%20Simon%20Pasquier%202022,03%2012:12:28%20UTC