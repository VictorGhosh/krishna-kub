# readme

this is not a real readme yet just notes

### Structure

- ansible/
    -   each role starts with `cluster_` if operates on the kube cluster, `hyper_` if it operates on the unraid virsh, or `local_` if it runs from the my pc.
    -   partial playbooks
    -   site.yml is a full build
    -   full rebuild including taring down the vms and rebuilding run from `ansible-playbook playbooks/site.yml -e rebuild=true`
    - all playbooks should be run with working dir in ansible/ so cfg is picked up correctly

- kubernetes/
    -   apps/ - kube apps, split into apps/{namespace}/{app}/
    -   bootstrap/apps/ - add here for argo to manage
    -   infra/ infra apps, split into infra/{namespace}/{app}/