Learning from YouTube : 


Kubernetes :

Open source container orchestration 
Making containers highly available means no downtime 
Scalability or high performance basically users has high response time 
Disaster recovery —able to backup and restore the application or app data 
![alt](<img width="1114" height="1584" alt="image" src="https://github.com/user-attachments/assets/bc04330f-cfb1-447b-b2ba-c28c06252121" />)


POD—> 
Smallest unit in K8S 
Abstraction over container ..so that you can use any container technology underneath like docker and only interact with K8S
Generally meant for 1 app per POD but more than one app can be deployed in a POD , generally in case if you want to run a side car to an app in the same POD
Each POD gets its own internal IP address obviously not external one 
Containers in a POD are ephemeral I.e. they die say if it ran out of resources , app is crashed so near POD will be created by K8S and it will be assigned new IP address.

Service:
Each POD can be associated to a service which has permanent IP address and a DNS name
Service also works as a load balancer so if there are replica of a POD running it would send request to least busy service .s
Life cycle to POD and service not connected so even if a POD dies service IP won’t be changed 
Internal service : only accessible to internal app in other PODS 
External service : Making your app available  to external sources say over the internet 

Ingress:
Making external service URL to a meaning full name else it would be http://nodeipaddress:port of the service 
So request to a service would go to an Ingress first then Ingress would forward it to external service 
Routing traffic to K8S cluster

Configmap :
1. To store configuration data required for the application e.g. DB config else if you put the config with the app , it would need to rebuild the new image , push it to the repo and POD needs to be restarted with new Image 

Secret :same as configmap but to store encoded data like DB pwd and certs
 Volumes : 

K8S doesn’t manage data persistence so once the POD is restarted all the data will be gone
Volumes option let us attach a physical drive to the K8S cluster POD ,volume might in in the same node (local)where POD is running or remote could be on cloud or on prem 










Deployment :

This component of K8S will let us define replica of a POD for high scalability and makes it convenient 
In practical we don’t create POD directly instead we use deployment where we define POD and its no of replica needed 



3. Important point to note is DB can’t be replicated using deployment as it has state basically Data , so to maintain Data consistency you must know which POD is writing to it and which is reading from it cause replica will share the same DB.						




Statefulset:

Statefull apps or DB’s should be created using this K8S component not using deployment 
Its common practice to host DB outside the K8S cluster cause its is more tricky to maintain DB state even using statefulset 





K8S architecture:

Nodes : 

Cluster services which has multiple POD running on it. Each POD has container running in it. It is actual physical machine where PODs are running 
Do actual work so known as worker node
Must have three process installed for it to function properly 
Container run time e.g. docker 
Kubelet: services which interacts with Node as well as the container and it starts the POD with container inside it
Kube proxy :forwards the each and every service request to POD/apps, it is intelligent enough to forward the service request to the POD running in the same node instead of  replica POD running in another node thus avoiding network traffic congestion.
Master Node:

Master node has managing processes to manager cluster and its state, when to schedule a POD, restart , making new POD to join cluster node etc 
It controls the worker nodes as well as cluster state
3. Master node has 4 services running on it 

API server :  —> a cluster gateway 
		    —> any update to cluster or query the cluster is done via this, using client 
		    —> client can be : kubectl ,Kubernetes dash board or K8S API
		—> authenticate/authorize any request coming for cluster then only forwards it to other processes 




Scheduler :
—>just Decides where to put the POD or where new POD should be scheduled 
—>but Kubelet actually starts the POD once it is scheduled by scheduler 

Controller manager :
—>keeping an eye on the cluster to see if any POD dies , detects state changes i.e. crashing of POD 
—>it tries to recover cluster state as soon as possible if state changes is detected say POD dies 
—>Sends request to scheduler to schedule POD start up

Etcd: key value store of the cluster state , cluster brain , all the info is stored for Master management processes 


—>Etcd data is crucial for maintaining the cluster state so it must be replicated and to do that K8S maintains multiple Master nodes 
—> in the clustered master node API server is load balanced and etcd is distributed between the master nodes 



Minikube:
minikube provisions and manages local Kubernetes clusters optimized for development workflows.

—>It creates virtual box in your local machine as it requires virtualization in your machine
—> you can run one node K8S cluster in the virtual box 
—> it is one node K8S cluster which has Master as well as worker process running in it 
—> preinstalled docker as container run time 
		



Kubectl: commond  line tool to communicate to API server of Master processes

—> to communicate with any type of K8S cluster be it cloud or Minikube 



Installing brew :

—>Go to site :https://brew.sh/ and copy run command 

—-> Run below on the terminal :
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

—>Next steps:
- Run these two commands in your terminal to add Homebrew to your PATH:
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' 

>> /Users/prafullshukla/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)”

Run brew help to get started

- Further documentation:
    https://docs.brew.sh/

—>Turn off brew analytics to send the data from Mac:

brew analytics off

—> finding where home-brew is installed 

prafullshukla@Prafulls-Air ~ % ls -a /opt/homebrew

Before installing anything :

brew update

Installing hyperkit:
Brew install hyperkit


prafullshukla@Prafulls-Air ~ % brew install hyperkit
hyperkit: A full installation of Xcode.app 9.0 is required to compile
this software. Installing just the Command Line Tools is not sufficient.

Xcode can be installed from the App Store.
Error: hyperkit: An unsatisfied requirement failed this build.

—> seems like it failed due to missing Xcode.app 9.0 

—> go to apple store and download Xcode by Apple 


—>Run brew install hyperkit again 

If it fails again like below 

Error: hyperkit: no bottle available!
You can try to install from source with:
  brew install --build-from-source hyperkit


Then install from build from source 

brew install --build-from-source hyperkit

Since it is still failing I will go with Docker for Desktop as it comes with HyperKit


HyperKit installation
If Docker for Desktop is installed, you already have HyperKit


Now starting Minikube using docker hypervisor 
minikube start —vm-driver=docker



kubectl create deployment nginx-depl —image=nginx

kubectl get deployment

kubectl get pod

kubectl get replicaset


Deployment automatically manages replicataset 

Below cmd will create auto generated configuration yaml file 

kubectl edit deployment nginx-depl

Checking the logs :

kubectl create deployment mongo-depl —image=mongo

kubectl get pod

NAME                          READY   STATUS    RESTARTS   AGE
mongo-depl-5fd6b7d4b4-p5pmn   1/1     Running   0          18s
nginx-depl-7fc44fc5d4-r5qjz   1/1     Running   0          13m

Now you can check the logs of the POD 


kubectl logs mongo-depl-5fd6b7d4b4-p5pmn

To get more info of the POD 

kubectl describe pod  mongo-depl-5fd6b7d4b4-p5pmn



Go to POD using -it interactive terminal 

kubectl exec -it mongo-depl-5fd6b7d4b4-p5pmn -- bin/bash

It will take you to the container of MongoDB as root user 

And exit using exit commond there 

To delete the PODs ..
kubectl delete deployment mongo-depl


Kubenetes configuration file : 

Apply commond :
Kubectl apply -f nameofthefile.yaml 


When you get error like “got "string", expected “map”" when executing yaml file 

error: error validating "nginx-deployment.yaml": error validating data: ValidationError(Deployment.spec.template.spec.containers[0].ports[0]): invalid type for io.k8s.api.core.v1.ContainerPort: got "string", expected "map"; if you choose to ignore these errors, turn validation off with —validate=false

Make sure wherever it is complaining has space in it e.g. 

This would give above error 

ports:
            -  containerPort:8080

And to fix this do this 

ports:
            -  containerPort: 8080


—->So template in Deployment yaml config file is blue print of the POD

—> to print more information of the POD their end points etc 

Use kubectl get pod -o wide 



Commond to get deployment in a yaml file and store it to some file name 
kubectl get deployment nginx-deployment -o yaml >nginx-deployment-k8sgenerated.yaml

—>
Now deleting POD via file 

kubectl delete -f nginx-deployment.yaml

Creating Demo project using K8S:

—>Demo will consist of MongoDB DB which will be accessed by Mongo Express 

—> MongoDB will only be accessible internally via internal service using id/pwd for authentication 

—> MongoExpress will have external service so that it can be accessed by browser 

—> config map will have url of the DB

—> secret for storing DB id/pwd 



To get all the component running in a cluster :
kubectl get all

—>The MongoDB server in the image listens on the standard MongoDB port, 27017
—> how to encode string say username to base64 encoded 
Echo -n ‘username’ | base64
dXNlcm5hbWU=


Creating secret:
kubectl apply -f mongodb-secret.yaml


External service port:
nodePort: in service represents external service port 

After creating a mongoDB and mongo-express 


If you see mongo-express-service doesn’t have External-IP assigned to it and Minikube doesn’t do it same way actual K8S does in prod 





So to get the external IP of the service 
Use minikube service commond like below ..it will launch the mongo express on the browser too ..

Basically it will tell you use http://127.0.0.1:55455/ to launch mongo express




Below is the flow of the service calls if DB is created using mongo express UI :






Deleting all the deployments :
kubectl delete deployments mongo-express-deployment mongodb-deployment

You want to delete everything created using a complete yaml file 

kubectl delete -f demo-setup/mongodb-demo-complete.yaml
Namespace:

—-> Organize resources in namespace

—> virtual cluster inside a cluster 

Default namespace by K8S:

kubectl get namespace
NAME              STATUS   AGE
default           Active   2d1h
kube-node-lease   Active   2d1h
kube-public       Active   2d1h
kube-system       Active   2d1h

Kube-system :Kubernetes system related resources are managed there , master processes, configmap etc

Kube-public: public accessible resources are managed here

—>it doesn’t require authentication 

e.g. kubectl cluster-info 

Kube-node-lease: holds node info , its availability


Namespace:if we don’t create new namespace ,all the resources created would go into default namesake

—> use namespace to organize resources like database namespace with all the DB related resources , Monitoring , Elastic stack , NginX-Ingress namespaces etc

E.g. kubectl create namespace demo-mongodb 







Blue/green : so you can two version of apps in same cluster using namespaces 

Blue version -which is active in production 

Green version - next version , under deployment 

Using namespaces both blue /green version of apps can share common resources too like Nginx-ingress controller, Elastic search etc 

Another use of namespace : is to limit access to resources to different teams 

—> also limit the CPU, RAM, Storage per namespace 

Namespace limit:  each namespace must define its own configMap, secret..as it can’t be shared across the namespaces 

—> services across the namespace can be shared 

E.g. db_url: servicename.namespace



Not all the components can be put under namespace as there are few global resources which don’t have namespace like volume, node 

Get the list of global resources 


kubectl api-resources —namespaced=false


To get all the resources which have namespace :
kubectl api-resources —namespaced=true

—> if we don’t provide the namespace resources will be created in default namespace 

—>E.g. if we create below configmap using yaml config

kubectl apply -f demo-setup/mongo-express-configmap.yaml 
configmap/mongo-express-configmap created

—->And try to get the configmap 

kubectl get configmap
NAME                      DATA   AGE
kube-root-ca.crt          1      2d10h
mongo-express-configmap   1      11s

—> above commond is same as getting configmap from default namespace 

kubectl get configmap -n default
NAME                      DATA   AGE
kube-root-ca.crt          1      2d10h
mongo-express-configmap   1      66s

—> now if we try to read the configmap into yaml 

kubectl get configmap -o yaml

It will show 

namespace: default

—> to create resource in the namespace 
First make sure namespace is there 

kubectl create namespace demo-ns

—>then create resources under it 

kubectl apply -f demo-setup/mongo-express-configmap.yaml --namespace=demo-ns

And check if it is created 

kubectl get configmap -n demo-ns
NAME                      DATA   AGE
kube-root-ca.crt          1      35s
mongo-express-configmap   1      26s

—>Or provide namespace config in the yaml file with metadata

metadata:
  name: mongo-express-configmap
  namespace: demo-ns

kubectl apply -f demo-setup/mongo-express-configmap-namespace.yaml


—> to delete the resource under the namespace , provide the namespace if namespace is not mentioned in the config yaml else it won’t find the resources in default NS

kubectl delete -f demo-setup/mongo-express-configmap.yaml -n demo-ns

Or 

kubectl delete -f demo-setup/mongo-express-configmap-namespace.yaml



Kubens:

—> Change the active namespace with kubens

brew install kubectx

—> now kubens command will list all the namespace in the cluster …active will be highlighted 

kubens
default
demo-ns
kube-node-lease
kube-public
kube-system

—> Now to change the active namespace from default to the other one use commond 

kubens namespace name

kubens demo-ns
Context "minikube" modified.
Active namespace is “demo-ns".

Now checking if namespace has been changed , see below active is demo-ns now 
prafullshukla@Prafulls-Air study % kubens        
default
demo-ns
kube-node-lease
kube-public
kube-system


External service vs ingress :


If you don’t want to expose the cluster node to internet using external service ..use ingress controller which would forward the traffic to cluster node running as internal service 


—> ingress controller :implementation of an ingress 


Sample external service looks like below :

—it is kind: service 
—type: LoadBalancer
— it has nodePort 

Kind: Ingress
It has rules: for host request to forward to internal service 


paths:
means url path mapping
http: under rules doesn’t correspond to host where app is available , it is where backend service or internal service is available 



—>for ingress to work you need ingress controller which is implementation of an ingress
—>ingress controller evaluates and processes rules defined in Ingress 

—> there are many third party implementation for the Ingress controller 

Kuberbetes provides K8S Nginx Ingress controller 

—> If K8S cluster is running in the cloud say AWS, Google cloud ..they provide out of the box K8S solutions 

They provide its own virtualized load balancer 


—> generally industries are using below set up where cloud load balancer is used to direct the traffic to Ingress controller 

Advantage : is you don’t need to implement load balancer ourselves 


—> when you have to provide load balancer implementation it can be done as a software or hardware solution say Proxy server 

—you need to provide public IP to this proxy server and open the port to public 



Install Ingress controller in minikube:
Run command : minikube addons enable ingress

minikube addons enable ingress
💡  After the addon is enabled, please run "minikube tunnel" and your ingress resources would be available at "127.0.0.1"
    ▪ Using image k8s.gcr.io/ingress-nginx/controller:v1.0.4
    ▪ Using image k8s.gcr.io/ingress-nginx/kube-webhook-certgen:v1.1.1
    ▪ Using image k8s.gcr.io/ingress-nginx/kube-webhook-certgen:v1.1.1
🔎  Verifying ingress addon...
🌟  The 'ingress' addon is enabled

This commond would start K8S default Ingress controller implementation I.e. NginX 

—-> now check where the nginx controller is started or not 

Get all the namespace 

kubectl get ns                        
NAME              STATUS   AGE
default           Active   3d1h
demo-ns           Active   15h
ingress-nginx     Active   71m
kube-node-lease   Active   3d1h
kube-public       Active   3d1h
kube-system       Active   3d1h

—> now get all the POD running in ingress-nginx ns 

kubectl get pod -n ingress-nginx
NAME                                        READY   STATUS      RESTARTS   AGE
ingress-nginx-admission-create--1-22q27     0/1     Completed   0          72m
ingress-nginx-admission-patch--1-jn4dr      0/1     Completed   1          72m
ingress-nginx-controller-5f66978484-mks99   1/1     Running     0          72m

—>checking if Kubernetes-dashboard is on ..its not showing up in the name spaces 

study % kubectl get ns                        
NAME              STATUS   AGE
default           Active   3d1h
demo-ns           Active   15h
ingress-nginx     Active   71m
kube-node-lease   Active   3d1h
kube-public       Active   3d1h
kube-system       Active   3d1h


—>Setting up dashboard in K8:

Run below or run locally copied dashboard-setup.yaml 

kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.4.0/aio/deploy/recommended.yaml

—->Now run below yaml config for creating a new user using service account mechanism of K8S and granting it admin user permission for logging to dashboard 

kubectl apply -f dashboard-setup/dashboard-adminuser.yaml

This will create service account admin-user and bind role to it 

serviceaccount/admin-user created
clusterrolebinding.rbac.authorization.k8s.io/admin-user created

—> creating JWT token for login 

kubectl -n kubernetes-dashboard get secret $(kubectl -n kubernetes-dashboard get sa/admin-user -o jsonpath="{.secrets[0].name}") -o go-template="{{.data.token | base64decode}}"

eyJhbGciOiJSUzI1NiIsImtpZCI6IkJsZXZ1cE96M3dVdkRMN0hxM2VqX0lHd21XQUYxRkxLM2ZfUTFaY2t2M3MifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlcm5ldGVzLWRhc2hib2FyZCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJhZG1pbi11c2VyLXRva2VuLXRsNzJ2Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQubmFtZSI6ImFkbWluLXVzZXIiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiI3ZDkxMjhjNy1lYTc0LTQ5ZTAtYWEwOS03OGIwN2NkNDE5ZWYiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6a3ViZXJuZXRlcy1kYXNoYm9hcmQ6YWRtaW4tdXNlciJ9.Yf8YF1WsxTzUuqKArM0N_2lvtatR9lgylzAw-eaC7lTmgjxLV8tM6SLroeU68fASa1AAIKd9YQV0GVtUAb4StGhzrwgQJZNQky0GmjJLlRceZMOeY0IqwbalWGHIFcJDsHnAN8RUfL-_JlL8pFb3qTIurFoil6fN31xxPGcThQFY5wWXPL1vogGmEWeKZ7IJbaNBS25Fy38hD9J8M7Kk9Hd2PMZPbUeY-ZMDuOpz4lPxQkygLc6LHbzgrbONutNZRXElak7OHhUn7oj0W0omXukleRv3L6QiD97lzLivvwrmXojhW2hYwtcGpkVCxyqy09UKmTGOat5Jm5n1SmnlOA%                             


—> now launch dashboard using 

kubectl proxy

Now go to browser to launch dashboard

http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login

And enter JWT token without % at the end




														







































Now Kubernetes dashboard is active namespace:

 kubectl get namespace
NAME                   STATUS   AGE
default                Active   3d3h
demo-ns                Active   17h
ingress-nginx          Active   3h8m
kube-node-lease        Active   3d3h
kube-public            Active   3d3h
kube-system            Active   3d3h
kubernetes-dashboard   Active   81m

—> to see everything running under Kubernetes-dashboard 

kubectl get all -n kubernetes-dashboard

Notice pod, services, deployment and replicaset running under dashboard namespace

—>since ingress controller is now running , we can create ingress rules 

—>ingress rule can be created to access K8S dashboard from the browser using some domain name we want to use 


—> if you see above services running under Kubernetes-dashboard ….
Service/kubernetes-dashboard is running as internal service as there is no external ip assigned to it ..it says <none> and running on 443 port 

—>dashboard POD is also running 
—> define dashboard-ingress accordingly 

paths:
        - backend:
            serviceName: kubernetes-dashboard
            servicePort: 443

—> creating dashboard ingress 

kubectl apply -f dashboard-setup/dashboard-ingresss.yaml

Host name used in the yaml is 

[kubernetesdashboarddemo.com](http://kubernetesdashboarddemo.com/)

—>
Now see [kubernetesdashboarddemo.com](http://kubernetesdashboarddemo.com/) is running at localhost address at port 80 

—> now you can add the entry in etc host file 

sudo vim /etc/hosts

Click I enter to edit 

And entry localhost [kubernetesdashboarddemo.com](http://kubernetesdashboarddemo.com/)

:wq for writing 

:q! To not do anything in the file 

—>ingress has default http backend which can be used to define custom error messages basically create a custom service with name default-http-backend and expose at port 80 internal service which will map to your custom error message handling POD /app

kubectl describe ingress dashboard-ingress -n kubernetes-dashboard
Name:             dashboard-ingress
Namespace:        kubernetes-dashboard
Address:          localhost
Default backend:  default-http-backend:80 (<error: endpoints "default-http-backend" not found>)


Ingress use cases:											


Multiple paths for the same hosts:
													


























Multiple sub domain instead of multiple path under same domain 


			





configuring TLS certificate in ingress :								




















































Helm:

—>package manager for kubernetes
—> to package yaml files and distribute them to repo 

Helm charts:

—> bundle of yaml files
—> create your helm charts with helm 
—>push them to repo for others to use 

—> you can look up helm charts via cmd line 

helm search <keywords>

Or in Helm hub 

—> it works as a templating engine 
—> you can define a common blueprint of your micro services deployment 
—>dynamically replace values using placeholders for deploying to various environments 
—> dynamically replace values for various version of the app deployment 

—> create a template yaml config and create values.yaml to provide the values 


























—>its very practical for CI/CD continuous integration and continuous deployment 




























Charts folder—> if it depends on other charts 

—> helm install <chartname>
—> to override values yaml file 
Helm install - - values=my-values.yaml <chartname>

—> to just override one of the values from values.yaml 

Helm install - - set version=2.0.0. <chart name>

—> helm is also used for release management 















Difference between Helm2 and Helm3 :
























—> so in helm 2 whenever you run a commond to install chart using client helm CLI , it will send a request to server (Tiller) running on K8S cluster 

—> Tiller maintains history of the chart execution 


—> you can use upgrade commond to upgrade the current chart changes basically current deployment 

Helm upgrade <chartname>

—> you can rollback if something goes wrong with the new set of yaml files 

Helm rollback <chartname>































Downside of Helm2 and why helm3 came into picture :






























Tiller can create,update delete component , has too much permission 

























—> kubernetes doesn’t give you data persistence out of the box 
—>restarting POD would delete all the data related to the POD
—>you need storage which is independent of the POD lifecycle 
—>may be your app is reading or writing files to some place which should be persistent 
—>data should also be available all the time to all the node in a cluster as we don’t know what node would have new POD created in case of failure of the POD 













































—>kubernetes doesn’t maintain your storage ..you need to do it 
—> it just provide a way to access it 
—> so just a plugin to cluster where you can have multiple persistent volume where you can define storage backend be it NFS , cloud or local 



























Another example using google cloud storage	

























































































For using storage needed by a app basically POD , claim needs to be defined which would claim the PV 
























—> important point to note is Persistent volume are not name spaced so claim has to be on the same namespace as POD using the claim 

—> once volume is found using PVC , it is mounted to container where POD is running using mountPath configuration 

—>FYI GlusterFS is a scalable network filesystem in userspace. GlusterFS is free and open-source software.




















You can create local volume while creating POD

























—> you can define combination of the volume needed by a POD , say it uses local volume config-map , secret …then uses remote AWS backed persistent volume ..it can all be defined when creating POD

























Storage class:















































—>provisioner attribute tells K8S who is the provider of the volume 

—> internal provisioner :what kubernetes provides to talk to storage providers, and it has [kubernetes.io](http://kubernetes.io/) prefix 

—> storage class is configured in a persistentvolumeClaim 









































—> application POD deployed using deployment basically stateless apps gets the POD name with random hash like my-app-f5c304e

—> in case of statful apps deployed using statefulset replica PODs are not identical they have POD identity 

—>replica POD in statefulset deployment can’t be created or deleted randomly like in stateless apps 















































—>These worker and Master PODs of a DB never use the same physical storage and they have their own copy /replica of storage 
—>Since they don’t use same DB they need to synchronize the Data continuously 
—>each POD maintains its own state in the PV it is associated to like master POD or slave POD etc 
—>local storage is always tied to a specific node but PV is available to all node in a cluster 




























































—>statefulSet has 2 important characteristics 
















































—> containerization is good fit for stateless apps 



Kubernetes services :

Service: 

—> Each POD has its own IP address
—> POD are ephemeral -i.e. destroyed frequently so new POD which his created will have new IP address so you can’t use IP to call POD 
—>Service provides stable IP address 
—>Service also does load balancing between the PODS

ClusterIP Services:
—>Service default type , internal service 
Say we have two container running in a POD, one app at 3000 port and other side car collecting logs from the app at 9000 port 


—> POD gets an IP address from the IP address range assigned to a node 
Kubectl get POD -o wide to see IP assigned to POD
—>Say we have defined replica of the PODs so in a cluster set up we would define ClusterIPService which would load balanced the request coming from Ingress 
—> SO Ingress would have rules defined to pass the call to backend service with Name and port ..basically where ClusterIP service is running 
—>each service gets an IP address and port too
—>now look at the service yaml , it has a port where it is running and target port where it will forward the requests to which is micro service POD port 









Now how to find out which POD to forward request to cause we have multiple POD running 
—> service has selector which has label info , key value pair which is defined when PODs are created 
—>so service would try to find all the Pods with metadata : labels: (app: micro service-one)

















Say we have 3 POD running with the same labels then those will be registered as service end points where incoming request will be forwarded to by ClusterIP service.			—> lets look at the set up where we have our app is running which is load balanced, and it is talking to MongoDB which is also load balanced ..but in MongoDB we have a side car Prometheus running on a different port than MongoDB and it is exposing /mterics endpoint to Prometheus UI for analytics 
—>so basically MongoDB service is exposing two Ports one for our UI apps and other for Prometheus , this is called multiport services
						
—> In this case Service has to define two ports and name them too 

Headless service type:























—>If POD calls service to talk to other POD , it would be load balanced and service would froward request to randomly selected POD
—>in case of stateful apps like MongoDB,Elastic Search ,My Sql etc PODs have sticky identity , they are not identical 
—>Now to know the POD ip for communication there are two options 
Calling K8S API server to get the list of POD running but it is inefficient 
DNS lookup ..but it would give you the Cluster IP not POD IP 
So to get the IP of POD define Service as spec clusterIP: None ..making it headless service 



















—>For ClusterIP service type is not needed as it is default type
NodePort service:  
—>ClusterIP service is internal service , only available in node while Node Port make a service available to external traffic on a fixed port on a worker node 

 






































—>Node Port range is fixed 30000 - 32767
—>its not secure as external component access the service by calling on IP of worker node and node port 
























LoadBalancer service type:

—>cloud providers provide native load balancer service implementation which can be used 
—>When ever load balancer is created NodePort and ClusterIP services are created automatically by Kubernetes.
























NodePort in this case won’t be accessible to external world directly , only via Load Balancer