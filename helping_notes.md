# Important Notes & Runtime Commands

Configure the AWS user credentials:
`aws configure`

We can connect with our EKS using Kubernetes CLI with the help of following command:

`aws eks update-kubeconfig --name mycluster_name --region myregion`

The following command displays which Kubernetes cluster we are connected with:
`kubectl config current-context` 

