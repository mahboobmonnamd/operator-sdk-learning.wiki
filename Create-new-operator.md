# Create new Operator
In this page we can see how to setup new project with the help of operator-sdk and what we should check before doing it.

## Prerequisites
1. Install all the tools mentioned in previous page
2. Check we have permissions in cluster. 
```sh
kubectl auth can-i create deployments
```
> This should give response as 'yes'

### Create new Project
Create a new project directory and initialise the project
```sh
mkdir simple-web-app-operator
mkdir simple-web-app-operator && cd $_
operator-sdk init --plugins go/v4-alpha --domain 4m.fyi --owner "Mahboob" --repo github.com/mahboobmonnamd/operator-sdk-learning
```

This should download some packages from internet and create some files with above config. Let us break the init command below

| Command | Purpose |
| ------ | ------ |
| operator-sdk | Will use the sdk which we installed earlier |
| init | Initialise the new operator sdk project. |
| --plugins | To add plugins we need for the project. Here we have added 'go/v4-alpha' plugin to support apple silicon. This is optional |
| --domain | Provide any domain of your choice. It is mandatory |
| --owner | Specify Owner name.  It is mandatory|
| --repo  | Specify repo url.  It is mandatory|

Open the folder to see the entire scaffolding of the repo.

