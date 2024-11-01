## Creating the Secret

### From IBM Software Central / Red Hat Marketplace Pull Secret

* https://swc.saas.ibm.com/en-us/software-central/account/keys
* https://swc.saas.ibm.com/en-us/redhat-marketplace/account/keys

`oc create secret generic redhat-marketplace-pull-secret --from-literal=PULL_SECRET="$MY_RHM_PULL_SECRET"`

### From IBM Entitlement Key

* https://myibm.ibm.com/products-services/containerlibrary

`oc create secret docker-registry ibm-entitlement-key --docker-server=cp.icr.io --docker-username=cp --docker-password="$MY_ENTITLEMENT_KEY"`


## Checking the Secret

### IBM Software Central / Red Hat Marketplace Pull Secret

Get the token from the cluster

`oc get secret/redhat-marketplace-pull-secret -o=jsonpath="{.data.PULL_SECRET}" | basenc --base64 -d`



### IBM Entitlement Key

Get the token from the cluster

`oc get secret ibm-entitlement-key -o=jsonpath="{.data.\.dockerconfigjson}" | basenc --base64 -d | jq -r '.auths."cp.icr.io".password'`


### Check the token with sample go code

You should now have the [JWT token](https://jwt.io/introduction), consisting of three parts separated by dots

The operator uses the same JWT library as the following sample, executing the same DecodeSegment() check.

https://go.dev/play/p/EY51GUYAi9T


If the operator has logged `"error": "unable to decode jwt: could not base64 decode signature:"`
 
`"illegal base64 data at input byte 43"` most often means additional whitespace was added to the token string