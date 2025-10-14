# GitOps-by-DevOpsMolvi

## What is GitOps?

GitOps is a DevOps practice where Git is the single source of truth for infrastructure. GitOps stores all project infrastructure in Git repositories. In other words, GitOps is used to manage the entire infrastructure and application lifecycle through Git repositories.

## GitOps tools

There are a number of GitOps tools but I would like to mention the most frequently used tool and it is **ArgoCD**.

## What is ArgoCD?

Argo CD is a Kubernetes-native continuous deployment tool. ArgoCD is also known as the CD [continuous delivery] tool for Kubernetes. ArgoCD is a powerful GitOps tool that synchronizes the Kubernetes resources with the Git repositories. When ArgoCD's automatic sync policy is enabled, as soon as we push the change to the GitHub repository, ArgoCD will detect the update and automatically apply it to our Kubernetes cluster.

## Create a Kubernetes Cluster on AWS using EKS(Auto-mode)

