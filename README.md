# vtds-application-demo

A simple demonstration Application Layer implementation for the
Virtual Test Development System (vTDS). It deploys a pair of small mock
services, a "Fake System Manager" (FSM) and a "Simple Content Server"
(SCS), onto the Virtual Nodes of a cluster, so that you can show
connectivity between two otherwise isolated networks.

## Description

The layer is designed for use with a cluster that has:

- one Virtual Network containing "non-SCS" and "SCS" Virtual Nodes,
- a second Virtual Network containing "non-FSM" and "FSM" Virtual
  Nodes, and
- a third Virtual Network connecting the SCS nodes to the FSM nodes.

In that topology the non-SCS nodes cannot see the non-FSM or FSM nodes,
the non-FSM nodes cannot see the non-SCS or SCS nodes, and the FSM and
SCS nodes can talk to each other freely.

This layer does not create the networks or the Virtual Nodes, and it
does not enforce the isolation. Those come from the Provider, Platform
and Cluster layer configuration. The layer expects the Cluster layer to
define the node classes `fsm_node`, `scs_node`, `non_fsm_node` and
`non_scs_node`. The layer only deploys the demo services onto the FSM
and SCS nodes. An example stack that builds the whole topology is the
`vtds-fsm-connectivity.yaml` core configuration in
[vtds-configs](https://github.com/Cray-HPE/vtds-configs) (a variant
that uses GitHub layer sources is also provided).

### What the layer does

During `deploy`, the layer:

1. copies `fsm.py`, `scs.py` and `deploy_application_to_node.py` to the
   nodes of the matching classes (the deployment script and the
   application configuration are also copied to the Virtual Blades);
2. runs `deploy_application_to_node.py` on each node, which
   - adds the configured host entries to `/etc/hosts`,
   - installs the configured Debian packages,
   - creates a Python virtual environment in `/root/venv`,
   - installs the Python packages configured for the node's role, and
   - starts the FSM or SCS service as a daemon (other nodes get no
     service started).

The `prepare`, `validate` and `remove` operations do nothing at this
layer; `remove` leaves the cleanup to the lower layers.

### The mock services

Both services are small Flask applications that listen on port 5000 by
default.

- **FSM** serves `/muffin` and keeps a list of registered SCS
  instances at `/scs_list`. A `GET` of `/scs_list` retrieves each
  registered SCS's "scone" and returns the collected data.
- **SCS** serves `/scone` and `/fsm`. A `POST` of the FSM's address and
  port to `/fsm` registers the SCS with the FSM and retrieves the FSM's
  "muffin"; a `GET` of `/fsm` fetches the FSM's muffin again.

Exchanging a muffin and a scone over the connecting network
demonstrates that the FSM and SCS nodes can reach each other.

## Configuration

The layer's base configuration (`application` section) contains:

```yaml
application:
  debian_packages:        # installed during deployment
    - python3-venv
    - jq
    - curl
  python_deps:            # installed in /root/venv by node role
    fsm:
      - daemonize~=2.5
      - flask~=3.0
      - requests~=2.32
    scs:
      - daemonize~=2.5
      - flask~=3.0
      - requests~=2.32
```

Override these in your own configuration overlay if you need different
packages. Host aliases are supplied by the deployment (from the
cluster's addressing) and appended to `/etc/hosts`.

## Using the layer

The layer requires Python 3.10 or later. To use it, select it as the
Application Layer in your vTDS core configuration.

From PyPI:

```yaml
core:
  layers:
    application:
      package: vtds-application-demo
      module: vtds_application_demo
      source_type: pypi
      metadata:
        version: null    # null means the latest release
```

From GitHub:

```yaml
core:
  layers:
    application:
      package: vtds-application-demo
      module: vtds_application_demo
      source_type: git
      metadata:
        url: "git@github.com:Cray-HPE/vtds-application-demo.git"
        version: null    # null means the main branch
```

The other layers in your stack must provide a Cluster configuration
with the node classes and networks described above.
