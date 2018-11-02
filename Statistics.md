#Statistics

# Statistics

An SNMP poller called [SIMP](https://github.com/GlobalNoc/simp) is included with VCE for collecting network statistics. To configure SIMP,
use the information on this page and the helper configuration files that are located in `/etec/vce/simp`.

This guide assumes you will be running a dedicated SIMP instance which is only used by VCE. For more
complex configurations please see the [SIMP](https://github.com/GlobalNoc/simp) repository and its associated documentation.

## Configuration

There are three components to SIMP. The first is simp-poller; This collects data via SNMP directly from
your network devices and stores it in an in-memory database. The second is simp-data; This provides a
web based api into the in-memory database. The third is simp-comp; This transforms data into more useful
forms and provides it to the user.

### simp-poller

1. The OIDs collected by simp-poller are defined in `/etc/simp/config.xml`. While the default SIMP
configuration will likely yeild you some data, VCE requires a number of OIDs to be collected for its
graphs to be properly generated. Copy `/etc/vce/simp/config.xml` to `/etc/simp/config.xml` to
configure the correct OIDs.

2. Once the OIDs for VCE have been configured you must associate these with your VCE hosts. To do this
you would normally create a configuration file in `/etc/simp/hosts.d/`. Luckly VCE provides a script to
auto-generate these for you. To enable auto-generation open
`/etc/cron.d/vce.cron` and uncommend the `vce-simp-generator` line. Be sure to provide the SNMP
community string that your network devices use.<br/> _Note: At this time SNMPv2 is only supported._
    ```
    0 * * * * /usr/bin/vce-simp-generator --community public
    ```

### simp-data

This component is actually very simple and requires no special configuration. 
1. As stated above, the data collected by simp-poller via SNMP is stored in an in-memory database. The configuration for it is done in simp-data module.
2. In order to access data collected by simp-poller in the in-memory database, simp-data uses rabbitmq to issue data requests over http. <br/>

Due to modularity of simp architecture, RabbitMQ/database running on localhost or some other host can be integrated with the simp stack. This integration is done using the configuration file simpConfigData.xml. Copy `/etc/vce/simp/simpDataConfig.xml` to `/etc/simp/simpDataConfig.xml`. <br/> <br/>
Assuming that RabbitMQ/database is running on the same host as simp-data, this file contains the default configuration but it will need to be updated if RabbitMQ and simp-data hosts are separate.
 
### simp-comp


...









Once the VCE is updated to the latest version, please copy files from ```/etc/vce/simp/``` to ```/etc/simp/``` and update all the config files.

Please check the following for the description of each file.

/etc/simp/**simpDataConfig.xml** and /etc/simp/**compDataConfig.xml**:<br/>
These files contain redis and rabbitmq configuration for simp-data and simp-comp module. Please refer [GlobalNoc Simp](https://github.com/GlobalNoc/simp) in order to change configuration.


/etc/simp/**config.xml**:<br/>
The config file controls the collection interval, and the number of workers to use and what information to collect.


/etc/simp/**hosts.d/vce-switch.xml**:<br/>
This file contains details like IP of the switch, the community it belongs to, version of the switch, name of the switch and the group it belongs to. It contains example values and needs to be updated with actual switch configurations.
```
<!-- 
    IP: IP of the vce switch
    community: the community of the switch it belongs to. 'public' is the default community.
    snmp_version: '2c' is the default version that vce ships with.
    node_name: name of the switch
-->
<config>
    <host ip="127.0.0.1" community="public" snmp_version="2c" node_name="brocade.example.com">
        <group name="int"></group>
    </host>
</config>
```