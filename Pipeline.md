Here is the place where all the information required to understand deployment pipelines within our system. Currently, all repos use the same pipeline.

# Dependencies
[Github](https://help.github.com/) | [Travis](https://docs.travis-ci.com/) | [Kubernetes](https://kubernetes.io/docs/home/) | [Google Container Engine](https://cloud.google.com/container-engine/docs/)

# Architecture
Our pipeline current looks like this:

**Github** -> **Travis** -> **Kubernetes** -> **Google Container Engine**

The above more or less explains the flow of source code. However, Travis is the system that controls the entire process, more or less speaking with Github, Kubernetes, and Google Container Engine

### Github / Travis
From an engineers stand point, source code flows from Github into the rest of the pipeline. Travis, which is attached to a selected repository, will grab newly committed code, and import it into the Travis CI/CD system. It will then build the source code, run tests, ect. Basically, Travis does anything instructed by the `.travis.yml` file. An example file, used in `elt-connect-api`, can be found [here](https://github.com/effortless-technologies/elt-connect-api/blob/pipeline/.travis.yml).

### Kubernetes

### Google Container Engine