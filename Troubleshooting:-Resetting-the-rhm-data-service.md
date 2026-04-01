If the rhm-data-service pods fail to start, follow these steps to reset the rhm-data-service

1. Scale down the ibm-metrics-operator
   ```
   oc scale deploy ibm-metrics-operator-controller-manager --replicas=0
   ```
1. Delete the rhm-data-service statefulset
   ```
   oc delete sts rhm-data-service
   ```
1. Delete the rhm-data-service persistent volume claims, may take a moment for finalizers to complete
   ```
   oc delete pvc rhm-data-service-rhm-data-service-0 rhm-data-service-rhm-data-service-1 rhm-data-service-rhm-data-service-2
   ```
1. You may confirm the rhm-data-service persistent  volumes are deleted after the claims are deleted
   ```
   oc get pv
   ```
1. Recreate new rhm-data-service volume claims with the preferred storage class
	```
	oc apply -f - <<EOF
	apiVersion: v1
	kind: PersistentVolumeClaim
	metadata:
	  labels:
		app: rhm-data-service
	  name: rhm-data-service-rhm-data-service-0
	spec:
	  accessModes:
	  - ReadWriteOnce
	  resources:
		requests:
		  storage: 1Gi
	  storageClassName: YOUR-STORAGE-CLASS-NAME
	  volumeMode: Filesystem
	---
	apiVersion: v1
	kind: PersistentVolumeClaim
	metadata:
	  labels:
		app: rhm-data-service
	  name: rhm-data-service-rhm-data-service-1
	spec:
	  accessModes:
	  - ReadWriteOnce
	  resources:
		requests:
		  storage: 1Gi
	  storageClassName: YOUR-STORAGE-CLASS-NAME
	  volumeMode: Filesystem
	---
	apiVersion: v1
	kind: PersistentVolumeClaim
	metadata:
	  labels:
		app: rhm-data-service
	  name: rhm-data-service-rhm-data-service-2
	spec:
	  accessModes:
	  - ReadWriteOnce
	  resources:
		requests:
		  storage: 1Gi
	  storageClassName: YOUR-STORAGE-CLASS-NAME
	  volumeMode: Filesystem
	EOF
	```
1. You may confirm the rhm-data-service volumes are created after the claims are created
   ```
   oc get pv
   ```
1. Scale up the ibm-metrics-operator
   ```
   oc scale deploy ibm-metrics-operator-controller-manager --replicas=1
   ```
1. Confirm the ibm-metrics-operator-controller-manager pod starts and the new rhm-data-service stagefulset and pods are created
   ```
   oc get sts
   oc get pods
   ```