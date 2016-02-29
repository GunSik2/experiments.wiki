Run
``` bash
kubectl create -f examples/aws_ebs/aws-ebs-web.yaml

```
Actual AWS volume mount point at minion
- /var/lib/kubelet/plugins/kubernetes.io/aws-ebs/mounts/vol-6a371baa/index.html

Reference
- hhttps://github.com/kubernetes/kubernetes/tree/release-1.1/examples/aws_ebs
- http://kubernetes.io/v1.1/docs/user-guide/docker-cli-to-kubectl.html