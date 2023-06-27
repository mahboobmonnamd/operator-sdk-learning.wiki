# Create new Operator
In this page we can see how to setup new project with the help of operator-sdk and what we should check before doing it.

## Prerequisites
1. Install all the tools mentioned in previous page
2. Check we have permissions in cluster. 
```sh
$ kubectl auth can-i create deployments
```
> This should give response as 'yes'

## Create new Project
Create a new project directory and initialise the project
```sh
$ mkdir simple-web-app-operator
$ mkdir simple-web-app-operator && cd $_
$ operator-sdk init --plugins go/v4-alpha --domain 4m.fyi --owner "Mahboob" --repo github.com/mahboobmonnamd/operator-sdk-learning
```

This should download some packages from internet and create some files with above config. Let us break the init command below

| Command | Purpose |
| ------ | ------ |
| operator-sdk | Will use the sdk which we installed earlier |
| init | Initialise the new operator sdk project. |
| --plugins | To add plugins we need for the project. Here we have added 'go/v4-alpha' plugin to support apple silicon. This is optional |
| --domain | will be used as the prefix of the API group your custom resources will be created in. so all API groups will be <group>.4m.fyi It is mandatory |
| --owner | Specify Owner name. |
| --repo  | Specify repo url.  It is mandatory|

Open the folder to see the entire scaffolding of the repo. This will have basic scaffolding without api. In next section we will create api.

## [Create a new API and Controller](https://sdk.operatorframework.io/docs/building-operators/golang/tutorial/#create-a-new-api-and-controller)

This section we will see how to create new resource.

```sh
$ operator-sdk create api --group web-app --kind MyWebApp --version v1 --resource --controller
Writing kustomize manifests for you to edit...
Writing scaffold for you to edit...
...
...
```
This will scaffold the MyWebApp resource API at api/v1/mywebapp_types.go and the controller at internal/controllers/mywebapp_controller.go. Along with the above, we will config/.. which will hold many folders along with `crd` and `samples`.

## Start the custom logic
### Define Api
Define the API for the MyWebApp Custom Resource(CR) by modifying the Go type definitions at api/v1/mywebapp_types.go to have the following spec and status. These are the fields we will use it inside the reconcile and spec file which passed by the customer is also validated with this.

```go
// MyWebAppSpec defines the desired state of MyWebApp
type MyWebAppSpec struct {
	// INSERT ADDITIONAL SPEC FIELDS - desired state of cluster
	// Important: Run "make" to regenerate code after modifying this file
	// Image will be read in reconcile. "image" will be passed in the spec
	Image       string           `json:"image"`
	TargetPort  string           `json:"port"`
	StartHour   int              `json:"start"`
	EndHour     int              `json:"end"`
	Replicas    int              `json:"replica"`
	Deployments []NameSpacedName `json:"deployments"`
}

type NameSpacedName struct {
	Name      string `json:"name"`
	NameSpace string `json:"namespace"`
}
```

After modifying the *_types.go file always run the following command to update the generated code for that resource type:
```sh
make generate
```
This will update the *.deepcopy.go with the spec.


