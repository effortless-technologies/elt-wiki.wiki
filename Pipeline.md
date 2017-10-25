Here is the place where all the information required lives to understand deployment pipelines within our system. Currently, all repos use the same pipeline.

## Dependencies
[Docker](https://docs.docker.com/) | [Github](https://help.github.com/) | [Travis](https://docs.travis-ci.com/) | [Kubernetes](https://kubernetes.io/docs/home/) | [Google Container Engine](https://cloud.google.com/container-engine/docs/) | [Slack](https://slack.com/)

## Architecture
Our pipeline current looks like this:

**Github** -> **Travis** -> **Kubernetes** -> **Google Container Engine**

The above more or less explains the flow of source code to production. Travis is the CI/CD tool that controls the entire process, porting, testing, and delivering code and builds through the pipeline

### Github
From an engineers stand point, source code flows from Github into the rest of the pipeline. The engineer doesn't have to use Github any different to leverage the pipeline, thus process of taking the code and putting it into the pipeline is automated.

### Docker
Docker is a system in which allows an engineer to *containerize* an application. This allows one to push an *Image* to a *Cluster*. Clusters can live anywhere, on any OS, and run any code. The power Docker lies in this, in which allows engineers to push an app to many environments without worrying about cross-compatibility. It also allows for more efficient dependency management.

### Travis
Travis, which is attached to a selected repository, will grab newly committed code, and import it into the Travis CI/CD system. It will then build the source code, run tests, deploy builds, ect. Basically, Travis does anything instructed by the `.travis.yml` file found in the root of a repository. An example file, used in `elt-connect-api`, can be found [here](https://github.com/effortless-technologies/elt-connect-api/blob/pipeline/.travis.yml).

### Kubernetes
Kubernetes is responsible for orchestrating a cluster on a given web server image. Since we are Google Container Engine, Travis establishes a connection with the effortless cluster and uses Kubernetes to deploy a Docker image to the cluster. 

### Google Container Engine
Google Container Engine, also known as 'GKE', hosts *n* number of clusters for any purpose. A cluster is computing system that hosts containers, in our case, Docker containers. So, when Travis deploys, it authenticates to Google Cloud Engine, accesses the given project, accesses the given cluster, and then leverages kubernetes to actually deploy the Docker image to GKE.

### Slack
Our pipeline integrates Travis builds to post notifications with Slack. To integrate Travis with Slack, add the following line to the end of `.travis.yml` of :

```
notifications:
  slack: effortlessrental:W1T5KZKXVJXg9WraZTGx0VDh
```