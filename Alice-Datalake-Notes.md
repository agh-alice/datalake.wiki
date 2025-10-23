We will be using an *operational VM* which has all the tools, tokens and access keys already setup. To follow insturctions bellow ssh into:

`ssh almalinux@149.156.182.201`

## Update the code of DAGs

Before you start, make sure you can upload images to github container registry, instructions [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-to-the-container-registry)

```bash=
# Clone or pull latest changes
git clone git@github.com:agh-alice/datalake.git
cd datalake

# build docker image, tag with commit hash and pish
docker buildx build --platform linux/amd64 --tag  ghcr.io/agh-alice/spark-executor:$(git describe --tags --always) --push -f images/spark-executor/Dockerfile .
```

> While pushing images you are authorized using persnal token (PTA) owned by our operational [account](https://github.com/agh-alice-operational-account). The correct way to authenticate from the organization level is atm. broken see [here](https://github.com/orgs/community/discussions/24636) and [here](https://github.com/orgs/community/discussions/38467)

You can see that image was pushed to github [here](https://github.com/orgs/agh-alice/packages/container/package/spark-executor).

Now replace the image tag [here](https://github.com/agh-alice/datalake/blob/master/src/dags/utils.py#L17).

Commit and push changes.

Since we don't trust this system, make sure the image has been updated in airflow:

```bash
kubectl exec -n datalake -it datalake-worker-0 -- cat dags/repo/src/dags/utils.py | grep "spark.kubernetes.container.image="
```

[Run](http://airflow.149.156.182.201.nip.io/home) your job and check if it's running the correct image (no trust!):

```
# See your pods are actually running
kubectl -n datalake get pods -lspark-app-name=postgres-dump --field-selector=status.phase==Running -w

#Get images
kubectl -n datalake get pods -lspark-app-name=postgres-dump --field-selector=status.phase==Running -o jsonpath="{.items[*].spec.containers[].image}"

# Monitor logs
stern -lspark-app-name=postgres-dump --container-state=running
```


## Check the status of Posgress-es

To see how much space is left for ml-client postgress container execute:

```bash=
ssh almalinux@149.156.182.201 -- ssh -i plgridkeypair.pem almalinux@149.156.10.139 -- docker exec postgres-postgres-1 df
```

To see logs (execute from almalinux):
```
docker logs --tail 1000 postgres-postgres-1 2>&1 
```


To exec into posgress container run:

```bash=
# When you finish press clt+d to close your session.
ssh -t almalinux@149.156.182.201 -- ssh -ti plgridkeypair.pem almalinux@149.156.10.139 -- docker exec -it postgres-postgres-1 bash
```

## MlClient Diagnostics

Check status of mlclient pods

```bash=
ssh almalinux@149.156.182.201 -- kubectl -n monalisa-client get pods
```

Tail logs of all pods:

```bash=
# This command matches pod name, you can append a number to the end of the name to get logs of a single pod
ssh almalinux@149.156.182.201 -- stern -n monalisa-client mlclient-set
```

## Aiflow Diagnostics

Unfortunately, 2-3 services are installed under one umbrella chart in one namespace `datalake`, hence it's hard to easily determine which pods belong to airflow.

To get all pods in the namespace `datalake`
```bash=
ssh almalinux@149.156.182.201 -- kubectl -n datalake get pods
```

Ignore all pods 'site-sonar-dump-*' as they fail by default.

All others should be either `Running` or `Completed`


