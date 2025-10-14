# GitOps-by-DevOpsMolvi

## What is GitOps?

GitOps is a DevOps practice where Git is the single source of truth for infrastructure. GitOps stores all project infrastructure in Git repositories. In other words, GitOps is used to manage the entire infrastructure and application lifecycle through Git repositories.

## GitOps tools

There are a number of GitOps tools but I would like to mention the most frequently used tool and it is **ArgoCD**.

## What is ArgoCD?

Argo CD is a Kubernetes-native continuous deployment tool. ArgoCD is also known as the CD [continuous delivery] tool for Kubernetes. ArgoCD is a powerful GitOps tool that synchronizes the Kubernetes resources with the Git repositories. When ArgoCD's automatic sync policy is enabled, as soon as we push the change to the GitHub repository, ArgoCD will detect the update and automatically apply it to our Kubernetes cluster.

## Create a Kubernetes Cluster on AWS using EKS(Auto-mode)

It's pretty easy and straight-forward to create a Kubernetes Cluster on EKS using Auto-mode. Once created, open the Cloud Shell within the AWS console and run the following command:

`aws eks update-kubeconfig --region <your-region> --name <your-cluster-name>`

In my case, I have run the following command:

`aws eks update-kubeconfig --region us-east-1 --name devopsmolvi-eks`

Now I can see the worker nodes of my EKS K8s cluster:

<img width="968" height="85" alt="image" src="https://github.com/user-attachments/assets/a24ef2d0-44a7-4a59-9e7f-8cc071f3578f" />

## How to Install ArgoCD on K8s Cluster?

1. First of all, create a Namespace for ArgoCD

`kubectl create namespace argocd`

2. We can install ArgoCD with the following command using the official installation manifest:

`official installation manifest
