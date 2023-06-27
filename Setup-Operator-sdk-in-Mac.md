# Setting up operator sdk in local

This documentation will be based on Mac. For other platforms please visit the documentation website. Apart from operator sdk, we will have depend tools to make our sdk to test. We use [go lang](https://go.dev/) to develop operator sdk. Assuming we have `brew` installed.

- Install go lang
```sh
brew install go
```
This will install go language. 

- Install docker to have containerisation and we use minikube which will take docker driver.
```sh
brew install --cask docker
```
> Using `--cask` to have docker desktop installed.

- Install `minikube` for local k8s cluster using `docker`. After sucessfull installation, start the minikube
```sh
brew install minikube
minikube start
```
