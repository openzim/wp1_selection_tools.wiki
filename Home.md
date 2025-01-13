Welcome to the wp1_selection_tools wiki!


## How to run

This software is running on `mwcurator` machine as a Docker container.

Docker image tag is always `latest`, which is refreshed at every push to `main` branch.

Command to start the container is:

```
docker run --name=wp1_selection_tools --volume=/data/wp1_selection_tools/data:/data --volume=/data/wp1_selection_tools/replica.my.cnf:/
root/replica.my.cnf --volume=/data/wp1_selection_tools/remote:/remote --volume=/data/wp1_selection_tools/.ssh/:/root/.ssh --restart=alw
ays --detach=true ghcr.io/openzim/wp1_selection_tools
```

The tool is running thanks to a cron task.

Should you want to run it immediately, you can start it with:

```
??
```


