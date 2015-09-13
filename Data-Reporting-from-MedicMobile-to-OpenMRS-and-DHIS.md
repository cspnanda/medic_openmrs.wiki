# Setup
## OHIE Setup - Fully automated
This involves setting up ohie,openhim-mediator-xds,openmrs. The setup involves following software components along with the ohie,openers code.
* mongodb
* http
* nodejs,grunt and bower
* openhimcore
* tomcat
* openmrs
To setup the above components, use untar the puppet modules into /etc/puppet/modules. Puppet master setup is [here](https://docs.puppetlabs.com/guides/install_puppet/install_el.html)

`# tar -zxvf modules.tgz`

In the /etc/puppet/manifests/site.pp of the puppet master create node definition as

    node 'ohie' {
    include ohie,openhim-mediator-xds,mysql,openmrs,tomcat
    Class['tomcat']->Class['mysql']->Class['openmrs']
    }