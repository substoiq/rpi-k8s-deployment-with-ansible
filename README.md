### Bare metal installation of K8S on Raspberry Pi 4 with Ansible Playbook scripts

Run ansible-playbook main.yml to install Kubernetes on Raspberry Pi 4

Update the inventory file with the right names of the Raspberry Pi 4 nodes that are used in the planned deployment. In this case there is a difference in the cluster names and the nodes in the clusters. k8s-red and k8s-blue.

k8s-red = PRODUCTION
k8s-blue = DEVELOPMENT

TODO:

- [ ] Convert the kubectl commands from using command line to using the Python Kubernetes client library
- [ ] simplify the Ansible playbook scripts
- [ ] Remove unnecessary steps in the playbook scripts
- [ ] Limit the amount of wait time in the playbook scripts
- [ ] Build more check in the playbook scripts to check if parts of the installation has already been done
- [ ] xx
