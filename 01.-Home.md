# Welcome to the operator-sdk-learning wiki!

## What is operator sdk?

The Operator SDK provides the tools to build, test, and package Operators. Initially, the SDK facilitates the marriage of an application’s business logic (for example, how to scale, upgrade, or backup) with the Kubernetes API to execute those operations. Over time, the SDK can allow engineers to make applications smarter and have the user experience of cloud services. Leading practices and code patterns that are shared across Operators are included in the SDK to help prevent reinventing the wheel.

The Operator SDK is a framework that uses the controller-runtime library to make writing operators easier by providing:

* High level APIs and abstractions to write the operational logic more intuitively
* Tools for scaffolding and code generation to bootstrap a new project fast
* Extensions to cover common Operator use cases

> Operator sdk helps to extend the k8s functionality by writing custom code.

![Operator sdk capabilities](https://github.com/mahboobmonnamd/operator-sdk-learning/blob/8dd611e6278947bddbba2f2ecf31e7d247f37687/docs/images/operator-sdk-capabilities.png)