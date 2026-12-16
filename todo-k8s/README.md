0. launch cluster (minimum of t2.medium or t3.medium one control and two workers)

1. create workspace -> kubectl create ns todo-app

2. create secret through command ->

kubectl create secret generic postgres-secret \
 -n todo-app \
 --from-literal=POSTGRES_DB=todo_db \
 --from-literal=POSTGRES_USER=postgres \
 --from-literal=POSTGRES_PASSWORD='postgres'

3. install argocd and then deploy the yml files from todo-k8s folder

4. install this in ec2 because it is req package to update image tags in gitops repo

sudo wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 \
 -O /usr/local/bin/yq

sudo chmod +x /usr/local/bin/yq
