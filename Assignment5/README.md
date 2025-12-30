ASSIGNMENT 5 – LOCAL KUBERNETES CLUSTER SETUP WITH ANSIBLE
=========================================================

This project installs and manages Cilium using Helm charts, providing an OS-independent and tool-based approach to Kubernetes networking automation.


The automation ensures:
- Kubernetes cluster creation
- kubectl configuration (kubeconfig)
- Cilium installation and verification
- Fully automated, repeatable execution

------------------------------------------------------------
PROJECT STRUCTURE
------------------------------------------------------------

![Project Structure](screenshots/01_tree.png)


------------------------------------------------------------
INVENTORY CONFIGURATION
------------------------------------------------------------

Inventory is defined locally and targets localhost for Kind-based cluster setup.

![Inventory Configuration](screenshots/01_inventory.png)

------------------------------------------------------------
ROLE DESIGN
------------------------------------------------------------

Two roles are used:

1. k8s_local_cluster
   - Installs prerequisites (docker, kubectl, kind)
   - Creates Kind cluster
   - Exports kubeconfig for kubectl
   - Verifies cluster and nodes

2. cilium
   - Depends on k8s_local_cluster (meta dependency)
   - Installs Cilium using Helm
   - Verifies Cilium components

The dependency is defined in:
roles/cilium/meta/main.yml

This ensures the Kubernetes cluster is always created before Cilium installation.

------------------------------------------------------------
PLAYBOOK
------------------------------------------------------------

The playbook calls only the cilium role.
The k8s_local_cluster role runs automatically due to meta dependency.

Playbook file:
setup-cluster.yml

------------------------------------------------------------
COMMAND
------------------------------------------------------------

Run the playbook from the project root:

ansible-playbook setup-cluster.yml --ask-become-pass

![Playbook Start](screenshots/02_playbook_start.png)

------------------------------------------------------------
CLUSTER CREATION OUTPUT
------------------------------------------------------------

During execution:
- Kind cluster is created
- kubeconfig is exported
- kubectl commands are validated

![Cluster Creation](screenshots/03_cluster_creation.png)

------------------------------------------------------------
KUBERNETES VERIFICATION
------------------------------------------------------------

Cluster verification includes:

Command:
kubectl get nodes

Expected output:
- Control plane node in Ready state
- Worker nodes in Ready state

------------------------------------------------------------
CILIUM INSTALLATION
------------------------------------------------------------

Cilium is installed using Helm after cluster verification.

![Cilium Installation](screenshots/06_cilium_install.png)

------------------------------------------------------------
CILIUM STATUS VERIFICATION
------------------------------------------------------------

Cilium components are verified after installation.

Command:
cilium status

Expected:
- Cilium: OK
- Operator: OK
- Envoy DaemonSet: OK

![Cilium Status](screenshots/07_cilium_status.png)

------------------------------------------------------------
KEY POINTS
------------------------------------------------------------

- Meta dependencies ensure correct execution order
- kubeconfig is exported explicitly for the user
- kubectl works without manual configuration
- Roles are reusable and modular
- Playbook execution is idempotent

------------------------------------------------------------
CONCLUSION
------------------------------------------------------------

This assignment demonstrates a clean, production-style Ansible setup for
local Kubernetes cluster provisioning and CNI installation with full automation.
