Welcome to the website wiki!

Keeping track of what pages i need to go after to add the full https example spec url

https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/

https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/

https://kubernetes.io/docs/tasks/administer-cluster/dns-horizontal-autoscaling/

https://kubernetes.io/docs/tasks/administer-cluster/configure-multiple-schedulers/

https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/ - split the kubectl get from create

https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/

https://kubernetes.io/docs/tasks/administer-cluster/ip-masq-agent/ => move "more docs sentence under agent guide"

https://kubernetes.io/docs/tasks/administer-cluster/running-cloud-controller/

https://kubernetes.io/docs/tasks/administer-cluster/limit-storage-consumption/

https://kubernetes.io/docs/tasks/administer-cluster/namespaces-walkthrough/ => move to yaml instead of json

https://kubernetes.io/docs/tasks/administer-cluster/namespaces/ => move yo yaml vs json

https://kubernetes.io/docs/tasks/administer-cluster/static-pod/ => wget the spec file rather than EOF

https://kubernetes.io/docs/tasks/administer-cluster/storage-object-in-use-protection/

# Inject Data chapter
https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/

https://kubernetes.io/docs/tasks/inject-data-application/podpreset/

# Run Applications chapter
https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/  => move the kubectl after the spec

change 

> In addition, the controller assigns each Pod a unique, stable name of the form <statefulset-name>-<ordinal-index>. In this case, that results in Pods named mysql-0, mysql-1, and mysql-2.

to 

> In addition, the controller assigns each Pod a unique, stable name of the form <statefulset-name>-<ordinal-index> which results in Pods named mysql-0, mysql-1, and mysql-2.

https://kubernetes.io/docs/tasks/run-application/rolling-update-replication-controller/

https://kubernetes.io/docs/tasks/run-application/configure-pdb/

# Run Jobs
https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/

https://kubernetes.io/docs/tasks/job/parallel-processing-expansion/

https://kubernetes.io/docs/tasks/job/coarse-parallel-processing-work-queue/

https://kubernetes.io/docs/tasks/job/fine-parallel-processing-work-queue/

remove the section about
> If you are working from the website source tree, you can go to the following directory and start a temporary Pod running Redis and a service so we can find it.

End user doesn't work from git repo

# Access Applications in a Cluster
https://kubernetes.io/docs/tasks/access-application-cluster/connecting-frontend-backend/  => add full url to nginx.conf

https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/ => change it to yaml definition

https://kubernetes.io/docs/tasks/access-application-cluster/configure-cloud-provider-firewall/

https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/#yaml  => fix this page, there are few things in 

# Application Introspection and Debugging




