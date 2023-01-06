This document refers to some data sources, conventions and rules while configuring a connection hub.

### Naming Instances

It's obligatory to use cluster domain names while naming instances. To learn cluster domain name, you can run:

```bash
kubectl get cm coredns -n kube-system -o jsonpath="{.data.Corefile}" \
  | grep ".local " \
  | awk -F ' ' '{print $2}'
```

Sample output will be:
```
cluster-one.local
```

It means that **YOU MUST** name that instance as `cluster-one`.