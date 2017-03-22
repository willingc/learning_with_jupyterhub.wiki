# Zero to JupyterHub in 15 minutes
A quick guide to creating your own JupyterHub deployment.


# TODO
[ ] Improve the “extending your setup” section with explanations for requesting more resources.
[ ] Add a “managing your jupyterhub” section that explains how to list users / resources / etc
[ ] Add instructions for connecting a docker image / github repo / etc.
# Intro

This tutorial lets you set up a JupyterHub installation on a Kubernetes Cluster (on Google Cloud), using Helm for managing installation & upgrades. Firstly, here’s a short breakdown of the tools we’ll use, and how they fit together:

# Tools for setting up jupyterhub
- [Google Cloud](http://cloud.google.com) will provide the computing power that we’ll use. This is a service provided by google that essentially allows us to use some of their computers. Fortunately, their computers are fancy, with lots of tools for scaling our usage up or down depending on our needs. There are lots of other cloud services out there (you may have heard of Amazon EC2) but we’ll focus on google for now.
  - You can access google cloud either a web based interface, or with an SDK you can download to your computer.
- [Kubernetes](https://kubernetes.io/) is a service that runs on cloud infrastructures, and actually does the communicating between computers on the cloud. Basically, a big challenge of cloud computing is that you want to interact with potentially lots of different computers. However, you want a single point-of-contact for controlling them. This is what kubernetes offers, and it’s what jupyterhub will utilize in order to increase the number of computers available if we need it.
  - We’ll interact with kubernetes via the Google Cloud terminal, or its SDK on our computer
- Git and GitHub are used for managing repositories of code, as well as keeping track of how these repositories change over time. In particular we’ll use a [github repository](https://github.com/data-8/jupyterhub-k8s) that the jupyterhub team has put together which contains a lot of useful configuration files to connect with google cloud and kubernetes. In addition, you’ll probably want to have some code show up on jupyterhub instances once users login, and a good way to do this is by hosting your code on github.
  - We can push / pull repositories from github using our terminal, and then instruct jupyterhub to automatically pull them into a new instance
- [Helm](https://github.com/kubernetes/helm/blob/master/docs/charts.md) is technically a part of kubernetes, but is worth describing here. Basically this is the language that kubernetes uses as “instructions” for building a particular computing architecture in the cloud. We can think of them like recipes for deploying the particular setup that we want.
  - We’ll create a helm file for our setup so that kubernetes knows how to deploy.
- YAML is a generic language for structuring text, that is used in many places. 
# Step-by-step instructions
## Setting up our cloud computing services + kubernetes
https://lh6.googleusercontent.com/K6RuUG7kt-DJH5aELuHSwLQM8oTj4qwmktVcR4EFqqHfL7s0szGH7I1SnXUQArIo-yRe7xI8cPlUwxfUyLs_evC5dPcPBJiSh0LxLI_RbO-Yad_7ZrQcVcQfNEAGKCO5En_MtmQU

1. Go to [https://console.cloud.google.com](https://console.cloud.google.com/).
2. Click the terminal button at the top right of the page (see figure) to open an interactive terminal in the browser. Alternatively [install and initialize](https://cloud.google.com/sdk/downloads) the gcloud command-line tools, which send commands to google cloud.
3. Create a kubernetes cluster on google cloud, by typing in this command:
    gcloud container clusters create <my-cluster> --num-nodes=3 --zone=us-central1-b
  1. `--num-nodes` tells google how many computers to spin up. The higher the number, the greater the cost.
  2. `--zone` tells google which computer center to use. The closer it is to whoever is sending the commands, the faster things will go.
4. Install kubectl, a tool for controlling kubernetes:
5. gcloud components install kubectl
6. Test kubectl. The output should show that 3 nodes are running:
  `kubectl get node` 
7. [Install helm](https://github.com/kubernetes/helm/blob/master/docs/install.md) 
    curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get | bash
## Setting up jupyterhub
  1. Clone our git repository:
  2. git clone [https://github.com/data-8/jupyterhub-k8s](https://github.com/data-8/jupyterhub-k8s)
  3. Generate two tokens that will be used to authenticate your jupyterhub instance. Run openssl *twice* and note each output:
    openssl rand -hex 32
  4. Go into the folder that was just created:
    cd jupyterhub-k8s
  5. Create a file called "config.yaml" to hold the various customizations describing our JupyterHub installation:
    nano config.yaml
  6. Insert these lines into the file. Make sure these aren’t curly quotes in your file.
    hub:
       cookieSecret: "TOKEN_1_FROM_ABOVE"
    token:
        proxy: "TOKEN_2_FROM_ABOVE"
  7. Save the file by hitting `ctrl + x` and make sure to answer ‘yes’ when it asks you to save.
1. **Getting it all running**
  1. Run `helm init` to prepare the kubernetes cluster for helm installation
  2. Run `helm install helm-chart --name=<NAME OF YOUR HUB> --namespace=<NAME OF YOUR HUB> -f config.yaml` 
    1. You can name it whatever you want!
    2. If you get a `release named XXX already exists` error, then you should delete this helm-chart by running:
    3. `helm delete htest --purge` 
    4. Then re-init by following this step again.
  3. After finishing, this will tell kubernetes to create the instances you configured with the `yaml` file. It will also spin up jupyterhub.
  4. You can see the pods being created with `kubectl --namespace=<NAME OF YOUR HUB> get pod`.
  5. Wait for the hub and proxy pod to get to running (the cull might be in error - ignore it for now, it’ll be fixed when [https://github.com/data-8/jupyterhub-k8s/issues/143](https://github.com/data-8/jupyterhub-k8s/issues/143) is fixed)
  6. You can find the IP to use for accessing the JupyterHub with `kubectl --namespace=<NAME OF YOUR HUB> get svc` - the external IP for the ‘proxy-public’ service should be accessible in a minute or two.
  7. The default authenticator is ‘dummy’ - any username / password will let you in! 
https://lh5.googleusercontent.com/zNIFrF0TmAKVO4RWXXiosPvl33_YdX_hqQJtN8zbSSILjbfEKZ3xCwc3kGkE7xDhIgpxAGQy-n01Ign8UPNSdbSD5qaIYRUOJx4dciHpwK-sduBms-njh7AhPmPk1_N7K51rHfOs

3. **Turning it all off**
  1. If you want to stop these resources from running, you’ll need to tell google cloud to explicitly turn off the *cluster* that we have created. This is possible from the GUI if you click on the hamburger menu (the 3 horizontal lines) in the top left, and then click on the `container engine` section. (see figure) Click on the container you wish to delete and hit the “delete” button.
  2. Alternatively, you can run the following command to delete the cluster of your choice.
    gcloud conatiner clusters delete <name> --zone=<zone>
  3. Now your cluster resources should be gone after a few moments - double check this or you will continue to incur charges!
# Extending your jupyterhub setup

We can explore setting other options, such as memory / cpu limits, different docker image and other authenticators now!

## Extending the helm configuration for better hardware

Link to helm configuration options: [https://github.com/data-8/jupyterhub-k8s/blob/master/helm-chart/values.yaml](https://github.com/data-8/jupyterhub-k8s/blob/master/helm-chart/values.yaml)

## Authenticating with OAuth2

JupyterHub's [oauthenticator](https://github.com/jupyterhub/oauthenticator) has support for enabling your users to authenticate via a third-party OAuth provider, including GitHub, Google, and CILogon. Follow the service-specific instructions linked to on the oauthenticator repository to generate your JupyterHub instance's OAuth2 client ID and client secret. Then declare the values in the helm chart.
**Example #1 (Google)**

    auth:
      type: google
      google:
        clientId: "yourlongclientidstring.apps.googleusercontent.com"
        clientSecret: "adifferentlongstring"
        callbackUrl: "http://<your_jupyterhub_host>/hub/oauth_callback"
        hostedDomain: "youruniversity.edu"
        loginService: "Your University"

**Example #2 (GitHub)**

    auth:
      type: github
      github:
        clientId: "y0urg1thubc1ient1d"
        clientSecret: "an0ther1ongs3cretstr1ng"
        callbackUrl: "http://<your_jupyterhub_host>/hub/oauth_callback"
# Common errors
1. I thought I had deleted my cloud resources, but they still show up.
  1. You probably deleted the specific nodes, but not the kubernetes cluster that was controlling those nodes. Kubernetes is designed to make sure that a specific set of resources is available at all times. This means that if you only delete the nodes, but not the kubernetes instance, then it will detect the loss of computers and will create two new nodes to compensate.
2. Something like “**could not find default credentials.See https://developers.google.com/accounts/docs/application-default-credentials for more information.**”
  1. Do `gcloud auth application-default login` and follow the prompts. The link provided has other options for advanced use cases.

