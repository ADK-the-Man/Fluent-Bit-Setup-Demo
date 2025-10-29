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


fields @timestamp, @message, @logStream, @log
| filter kubernetes.pod_name like "app-green-6568bf495d-kr7bz" and stream like "stderr" and log like /Error|Failed|Connection/
| sort @timestamp desc
| limit 10000

    "time": "2025-10-28T10:33:50.578741692Z",
    "stream": "stderr",
    "_p": "F",
    "log": "Database connection failed: Error: ER_ACCESS_DENIED_ERROR: Access denied for user 'root'@'192.168.14.175' (using password: YES)",
    "kubernetes": {
        "pod_name": "app-green-6568bf495d-kr7bz",
        "namespace_name": "default",
        "pod_id": "81ba3741-076b-4c6b-b334-59f3c2338366",
        "labels": {
            "app": "app",
            "pod-template-hash": "6568bf495d",
            "version": "green"
        },
        "host": "ip-192-168-26-67.ec2.internal",
        "pod_ip": "192.168.14.175",
        "container_name": "app",
        "docker_id": "7863621a12df33e75ffd477d56fc9039c48c1bd871b1779075bde1ebe86153df",
        "container_hash": "docker.io/adk4128/3tier-tester@sha256:01a5a6ebfc821b962158c95dc32ee4bedfed5b3f82a5335ae558086fa986af0f",
        "container_image": "docker.io/adk4128/3tier-tester:latest"


Error: Connection lost: The server closed the connection

FailedScheduling

Database connection failed: Error: ER_ACCESS_DENIED_ERROR: Access denied for user 'root'@'192.168.14.175' (using password: YES)",


Rough-Work

[OUTPUT]
    Name cloudwatch_logs
    Match kube.*,kube.events
    region us-east-1
    log_group_name /aws/eks/fluentbit-all-logs
    log_stream_prefix unified-

aws lambda add-permission 
--function-name LogErrorInspect 
--statement-id AlarmAction3
--action 'lambda:InvokeFunction' 
--principal lambda.alarms.cloudwatch.amazonaws.com 
--source-account 178647777869
--source-arn arn:aws:cloudwatch:us-east-1:178647777869:alarm:EKS_RCA_CLUSTER_2