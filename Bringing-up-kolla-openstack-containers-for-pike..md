This page describes the steps involved in bringing up the Openstack Containers packaged with Contrail in an effort to bring up a cluster based on Contrail micro services (using contrail-ansible-deployer). 

# Pre-requisites for the base host

The steps given below assume a **Centos 7.4** base host. 

1. `yum install -y epel-release `

3. Install Ansible 2.3 (centos by default will install 2.4 which does not work with kolla playbooks). Also the kolla playbooks require version 2.8 or greater of the jinja2 library.
```shell
    yum -y install centos-release-openstack-ocata
    yum -y install ansible-2.3.1.0
    yum -y install python-oslo-config
```
4. This is required for "keepalived" to work:
```shell
    modprobe ip_vs
```
5. `git clone https://github.com/Juniper/contrail-kolla-ansible.git`

6. `cd contrail-kolla-ansible && git checkout contrail/pike`

# Setting required parameters in the inventory
1. Ensure the following parameters are set in contrail-kolla-ansible/etc/kolla/globals.yml:
```yaml
    # This is the IP address where contrail services are running - will be used to configure the contrail neutron plugin
    contrail_api_interface_address: 192.168.1.50
    # The kolla containers from 4.1 build 8 are pushed into the following registry with the following image tag format - 10.84.22.43:5000/kolla/ubuntu-binary-<service>:4.0.0 So retain the following 5 parameters
    docker_registry: satellite.englab.juniper.net:5443
    docker_namespace: kolla
    kolla_base_distro: ubuntu
    kolla_install_type: binary    
    openstack_release: 4.0.0

    # Retain the following - these are workarounds to make kolla openstack talk keystone v2
    enable_keystone_v3: 'no'
    keystone_admin_url: '{{ admin_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_admin_port }}'
    keystone_admin_user: admin
    keystone_internal_url: '{{ internal_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_public_port }}'
    keystone_public_url: '{{ public_protocol }}://{{ kolla_external_fqdn }}:{{ keystone_public_port }}'

    # Refer to https://github.com/Juniper/contrail-kolla-ansible/blob/stable/ocata/ansible/group_vars/all.yml for explanations of each variable. Following parameters might need customization

    
    kolla_internal_vip_address: 192.168.1.150 <- This has to be a virtual IP
    network_interface: eth1
    kolla_external_vip_address: 192.168.1.150 <- This has to be a virtual IP and can be different from the one above. In that case the external_vip_interface also needs to be different.
    kolla_external_vip_interface: eth1
    neutron_plugin_agent: opencontrail
    rabbitmq_user: openstack

    neutron_opencontrail_init_image_full: "192.168.1.1:5000/contrail-openstack-neutron-init:4.1.0.0-6-ocata"
    nova_compute_opencontrail_init_image_full: "192.168.1.1:5000/contrail-openstack-compute-init:4.1.0.0-6-ocata"
    enable_host_ntp: "no"
    opencontrail_api_server_ip: "192.168.1.60"
    opencontrail_api_server_port: "8082"

```

# Setting required passwords
1. Ensure the following parameters are set in contrail-kolla-ansible/etc/kolla/passwords.yml
   Refer to the contrail/ocata branch of contrail-kolla-ansible repo for an example [here](https://github.com/Juniper/contrail-kolla-ansible/blob/contrail/ocata/etc/kolla/passwords.yml)

# Configure docker for insecure registry 
In order for the neutron_opencontrail_init_image_full nova_compute_opencontrail_init_image_full images to be pulled by docker,
make sure the file /etc/docker/daemon.json contains the following (if the file is not there, create it):
```
{
  "insecure-registries" : ["192.168.1.1:5000"]
  }
```

# Setting up the inventory
1. Refer to the official kolla documentation [here to setup the inventory](https://docs.openstack.org/kolla-ansible/ocata/user/quickstart.html).

2. In case of nested VMS, the following is required to spawn VMs:
```shell
    mkdir -p /etc/kolla/config/nova/
    vi /etc/kolla/config/nova/nova-compute.conf
    ....
    cat /etc/kolla/config/nova/nova-compute.conf
    [libvirt]
    virt_type=qemu
```

# Running the playbooks
1. Run the top-level playbook as below which will run all the required playbooks. 
```shell
    cd contrail-kolla-ansible/ansible && ansible-playbook -i inventory/all-in-one all.yml 
```

NOTE: There is no all.yml for pike yet. You need to run individual playbooks

## Or if you want more control by running each playbook sequentially as given below: 
1. Run the bootstrap playbook to setup the host with the required packages etc. to launch the open stack containers
```shell
    cd contrail-kolla-ansible/ansible
    ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=bootstrap-servers kolla-host.yml
```

2. Deploying the containers
```shell
     ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=deploy site.yml
```
3. Create the /etc/kolla/admin-openrc.sh file to setup the environment parameters if you want to run open stack cli client commands
```shell
     ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=deploy post-deploy.yml
```

#Install the python openstack client on the host:

```
yum install python-openstackclient
```