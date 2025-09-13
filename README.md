How to create a custom self-hosted runner on Kubernetes

For this project we are going to create a single node kubernetes cluster using kind on local machine.
I have taken reference from this video (https://www.youtube.com/watch?v=_F5ocPrv6io&t=1561s).

prerequisite:
1. Docker
2. Kind
3. Helm
4. Kubectl
5. A organization in github



1. Create a single node kubernetes cluster using kind
   2.  `kube create cluster --name local`

2. We will be using action runner controller, so we need runner scale set controller and runner scale set
   1. Lets create 2 directories, one is for controller and other one is runner set
      2. mkdir runner-scale-set-controller
      3. mkdir runner-scale-set
3. Lets go to controller directory and copy values.yaml from https://github.com/actions/actions-runner-controller/blob/master/charts/gha-runner-scale-set-controller/values.yaml
4. Lets create a release using helm,
        `helm install arc \\n--namespace arc-runner-set-controller \\n--create-namespace \\n-f ./values.yaml \\noci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller`

6. Now we need to create a github app,
   1. go to your organization on github
   2. click on setting tab
   3. Left side, click on Developer settings
   4. Click on Github Apps
   5. Provide name in github App name and organization url in Homepage Url.
   6. You can deactivate webhook by unchecking `Active`
   7. Go to organization permission, and give `Read and Write` to self-hosted runners and webhooks
   8. Click on `Create Github App`.
   9. Copy the App id.
7. Now we need to install the newly created github app
   1. go to your organization on github.
   2. click on setting tab.
   3. Left side, click on Github Apps under third-party Access
   4. You can see the app, click on install.
   5. From the url you can get the installation id and Copy the installation id.
8. Generate a private key for the app, go to the app, go to bottom, click on generate private key.
9. Now create a separate namespace in kubernetes, in this namespace, we will be creating secret and runner scale set
   1. `kubectl create namespace arc-runner-scale-set`
   2. `kubectl create secret generic your-github-app \\n--namespace=arc-runner-scale-set \\n--from-literal=github_app_id=<your github app id> \\n--from-literal=github_app_installation_id=<your github app installation id> \\n--from-literal=github_app_private_key="$(cat /path/to/your_private_key)"`

10. Lets go to another directory runner-scale-set and copy values.yaml from https://github.com/actions/actions-runner-controller/blob/master/charts/gha-runner-scale-set/values.yaml
    1. open the file, and provide your github organizaton url in `githubConfigUrl`
    2. provide your secret name in `githubConfigSecret`
    3. Enable the `maxRunners` and `minRunners` and provide your expected value.
    4. create a runner group on github and provide the name in `runnerGroup`.
       1. click on setting tab under your organization.
       2. On left side, click on `Actions` and `Runner Groups`.
          3. Click on New runner group, provide name for the runner group, select all repositories or selected repositories.
    5. provide a name of runner scale set `runnerScaleSetName`.
    6. Enable the dind type container mode for docker in docker mode.
    7. If you want to update the image under spec.containers.image, update it or you can keep it as it is. Most of the you need to update the image as it is bare minimum image

11. Now create a release using helm command,
    `helm install arc-runner-set \\n--namespace arc-runner-scale-set \\n-f ./values.yaml \\noci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set`