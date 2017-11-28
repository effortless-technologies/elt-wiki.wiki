Currently, we are running the entirety of production on a single GKE cluster. To access the cluster, one must acquire the `effortless.technologies@gmail.com` Google Cloud Engine credentials from a team member. A small understanding of kubernetes is required to easily use this documentation. Understanding the roles of pods, deployments, and services should suffice to get started.

## Technologies

[Google Cloud Engine](https://cloud.google.com/) | [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/docs/) | [Kubernetes](https://kubernetes.io/) | [Stack Driver](https://cloud.google.com/stackdriver/) | [Docker](https://www.docker.com/) ...

## Dependencies

The following CLI tools are required to access the production cluster.

[gcloud](https://cloud.google.com/sdk/downloads) | [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) *todo: more info is most likely needed to help guide a dev into authenticating with gcloud*

## Architecture

*todo: incomplete.. need to tastefully explain differences between cluster architecture and VMs*

### Connect to Cluster

First, after logging into `effortless.technologies@gmail.com`, go to the [Google Cloud Console](https://console.cloud.google.com/home) and make sure you are using the correct account (top right).

Next on the top left, there is a icon with 3 horizontal lines. Click on the icon, and a side menu on the left should pop out. Here, pinned to the top, and the main services of Google Cloud Engine in which we currently employ. 

Click on the `Kubernetes Engine -> Kubernetes Clusters` in the left menu.

All active kubernetes clusters should now be visible. Find the cluster named `efftlss-tech`. On the right side, there is button named 'connect'.

Click on the `connect` button and a sub menu pops up. Run the `glcoud ...` command in a terminal, and you should now be connected to the `effortless.technologies@gmail.com` Google Cloud Platform account.

Now running the `kubectl proxy` command with verify the previous process worked as expected. Once running, visit `localhost:8001/ui` and you can now see the kubernetes cluster.

### Using Cluster

The controlling the kubernetes cluster is done via the `kubeclt` CLI. The same sort of control is also available when using the kubernetes dashboard found via the command `kubeclt proxy` as done above.

##### Namespaces

Currently, all production server processes are in the `stage` namespace.

*todo: document.. we are currently using the stage namespace for all wp assets*

##### Get All (most)

```
$ kubectl get all -n stage
```
 
##### Get Pods

```
$ kubectl get pods -n stage
```

##### Get Services

```
$ kubectl get services -n stage
```      

##### SSH into production pod

```
$ kubectl exec -it <pod-name> -n stage -- /bin/bash
```
