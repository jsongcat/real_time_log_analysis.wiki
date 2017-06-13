## Required Softwares
Please refer to [here](https://github.com/apache/incubator-metron/tree/master/metron-deployment/vagrant/full-dev-platform).
```
$ sudo pip install ansible==2.0.0.2 
```

## Configuration
- Modify the following content in 'vagrantfile' 
```
$ cd metron-master/metron-deployment/vagrant/full-dev-platform
```
```
hosts = [{
    hostname: "node1",
    ip: "192.168.66.121",
    memory: “5120”,
    cpus: 2,
    promisc: 2  # enables promisc on the 'Nth' network interface
}]
```
- Delete the following content in 'metron_full_install.yml'
```
$ cd metron-master/metron-deployment/playbooks
```
```
- include: metron_install.yml
  tags:
    - metron
```
- Delete the following content in 'single-node-mv.yml'
```
$ cd metron-master/metron-deployment/roles/ambari_config/vars
```
```
# hbase_master: [HBASE_MASTER, HBASE_CLIENT]
# hbase_slave: [HBASE_REGIONSERVER]

# - hbase-env:
#     hbase_regionserver_heapsize: 512
#     hbase_master_heapsize: 512
#     hbase_regionserver_xmn_max: 512
# - hdfs-site:
#     dfs.replication: 1
#     dfs.namenode.checkpoint.dir: '{{ namenode_checkpoint_dir  }}'
#     dfs.namenode.name.dir: '{{ namenode_name_dir }}'
#     dfs.datanode.data.dir: '{{ datanode_data_dir }}'
#     dfs.journalnode.edits.dir: '{{ journalnode_edits_dir }}'

| union(hbase_slave) 
| union(hbase_master)
```

## Installation
- Navigate to the target directory
```
$ cd Documents/github/real_time_log_analysis/incubator-metron-Metron_0.2.1BETA_rc2/metron-deployment/vagrant/full-dev-platform/
```
- Install VM
```
$ vagrant up
$ ./run.sh
```

- Open another terminal and navigate to the target directory
```
$ cd Documents/github/real_time_log_analysis/incubator-metron-Metron_0.2.1BETA_rc2/metron-deployment/vagrant/full-dev-platform/
```
- Connect to VM
```
$ vagrant ssh
```
- Delete the following content in '/etc/hosts'
```
$ sudo vi /etc/hosts
#127.0.0.1      node1   node1
```