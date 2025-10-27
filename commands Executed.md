1. Creating Cluster via the Cluster Configuration
    eksctl create cluster -f eks-cluster-config.yaml

2.
aws eks update-cluster-config   --region us-east-1   --name eks-rca-2   --logging '{"clusterLogging":[{"types":["api","audit","authenticator","controllerManager","scheduler"],"enabled":true}]}'

3.
aws iam create-policy   --policy-name FluentBitCloudWatchPolicy   --policy-document file://fluentbit-policy.json

4.
aws iam create-policy   --policy-name CloudWatchAgentContainerInsightsPolicy   --policy-document file://cwagent-policy.json

5.
eksctl utils associate-iam-oidc-provider   --region us-east-1   --cluster eks-rca-2   --approve

6.
eksctl create iamserviceaccount   --name fluent-bit   --namespace amazon-cloudwatch   --cluster eks-rca-2  --region us-east-1   --attach-policy-arn arn:aws:iam::178647777869:policy/FluentBitCloudWatchPolicy   --approve   --override-existing-serviceaccounts

7.
eksctl create iamserviceaccount   --name cloudwatch-agent   --namespace amazon-cloudwatch   --cluster eks-rca-2   --region us-east-1   --attach-policy-arn arn:aws:iam::178647777869:policy/CloudWatchAgentContainerInsightsPolicy  --approve   --override-existing-serviceaccounts

8.
helm repo add aws-fluent-bit https://aws.github.io/eks-charts
helm repo update

9.
kubectl create namespace amazon-cloudwatch

10.
helm install fluent-bit aws-fluent-bit/aws-for-fluent-bit   --namespace amazon-cloudwatch   --set serviceAccount.create=false   --set serviceAccount.name=fluent-bit   --set cloudWatch.enabled=true   --set cloudWatch.logGroupName=/eks/fluentbit-logs   --set cloudWatch.logStreamPrefix=from-fluentbit   --set awsRegion=us-east-1


fields @timestamp, kubernetes.pod_name, message
| filter message like /BackOff|CrashLoopBackOff|ImagePullBackOff|ErrImagePull/
| sort @timestamp desc
| limit 20