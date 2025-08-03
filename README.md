# ACK Controller to manage aws services using EKS Cluster

## Pre-Requisites

1. EKS Cluster
2. Helm Installation
3. Install eksctl
3. Enable OIDC with in EKS

## Enable OIDC with in EKS Cluster

```bash
export EKS_CLUSTER_NAME=eksdemo
export AWS_REGION=us-east-1
eksctl utils associate-iam-oidc-provider --cluster $EKS_CLUSTER_NAME --region $AWS_REGION --approve
```

## Create ```ack-system``` Namespace

```bash
kubectl create ns ack-system
```

## Authenticate AWS services from EKS using IRSA

```bash
eksctl create iamserviceaccount \
  --name ack-admin-role \
  --namespace ack-system \
  --cluster eksdemo \
  --attach-policy-arn arn:aws:iam::aws:policy/AdministratorAccess \
  --approve \
  --region us-east-1
```

## Setup S3 ACK controller in EKS

```bash
export SERVICE=s3
export ACK_SYSTEM_NAMESPACE=ack-system
export AWS_REGION=us-east-1
export RELEASE_VERSION=$(curl -sL https://api.github.com/repos/aws-controllers-k8s/${SERVICE}-controller/releases/latest | jq -r '.tag_name | ltrimstr("v")')

aws ecr-public get-login-password --region $AWS_Region | helm registry login --username AWS --password-stdin public.ecr.aws
helm install -n $ACK_SYSTEM_NAMESPACE ack-$SERVICE-controller \
  oci://public.ecr.aws/aws-controllers-k8s/$SERVICE-chart --version=$RELEASE_VERSION --set serviceAccount.create=false --set=serviceAccount.name=ack-admin-role --set=aws.region=$AWS_REGION
```

## Create S3 bucket using ACK Controller

```bash
kubectl apply -f bucket.yaml
```

## Setup ec2 ACK controller in EKS for vpc, ec2 and other services creation

```bash
export SERVICE=ec2
export ACK_SYSTEM_NAMESPACE=ack-system
export AWS_REGION=us-east-1
export RELEASE_VERSION=$(curl -sL https://api.github.com/repos/aws-controllers-k8s/${SERVICE}-controller/releases/latest | jq -r '.tag_name | ltrimstr("v")')

aws ecr-public get-login-password --region $AWS_Region | helm registry login --username AWS --password-stdin public.ecr.aws
helm install -n $ACK_SYSTEM_NAMESPACE ack-$SERVICE-controller \
  oci://public.ecr.aws/aws-controllers-k8s/$SERVICE-chart --version=$RELEASE_VERSION --set serviceAccount.create=false --set=serviceAccount.name=ack-admin-role --set=aws.region=$AWS_REGION
```

## Create VPC using ACK Controller

```bash
kubectl apply -f vpc.yaml
```

## Setup IAM ACK controller in EKS

```bash
export SERVICE=iam
export ACK_SYSTEM_NAMESPACE=ack-system
export AWS_REGION=us-east-1
export RELEASE_VERSION=$(curl -sL https://api.github.com/repos/aws-controllers-k8s/${SERVICE}-controller/releases/latest | jq -r '.tag_name | ltrimstr("v")')

aws ecr-public get-login-password --region $AWS_Region | helm registry login --username AWS --password-stdin public.ecr.aws
helm install -n $ACK_SYSTEM_NAMESPACE ack-$SERVICE-controller \
  oci://public.ecr.aws/aws-controllers-k8s/$SERVICE-chart --version=$RELEASE_VERSION --set serviceAccount.create=false --set=serviceAccount.name=ack-admin-role --set=aws.region=$AWS_REGION
```

## Setup EKS ACK controller in EKS

```bash
export SERVICE=eks
export ACK_SYSTEM_NAMESPACE=ack-system
export AWS_REGION=us-east-1
export RELEASE_VERSION=$(curl -sL https://api.github.com/repos/aws-controllers-k8s/${SERVICE}-controller/releases/latest | jq -r '.tag_name | ltrimstr("v")')

aws ecr-public get-login-password --region $AWS_Region | helm registry login --username AWS --password-stdin public.ecr.aws
helm install -n $ACK_SYSTEM_NAMESPACE ack-$SERVICE-controller \
  oci://public.ecr.aws/aws-controllers-k8s/$SERVICE-chart --version=$RELEASE_VERSION --set serviceAccount.create=false --set=serviceAccount.name=ack-admin-role --set=aws.region=$AWS_REGION
```

## Create VPC using ACK Controller

```bash
kubectl apply -f eks.yaml
```
