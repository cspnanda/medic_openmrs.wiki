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

Now from the client node run 

    # hostname 'ohie.localdomain'
    # puppet agent -t

## DHIS Setup - Fully automated

In the /etc/puppet/manifests/site.pp of the puppet master create node definition as

    node 'dhis.localdomain' {
        include tomcat,mysql,dhis2
        Class['tomcat']->Class['mysql']->Class['dhis2']
    }

Now from the client node run 

    # hostname 'dhis.localdomain'
    # puppet agent -t

At the end of this, you should have a OpenMRS instance and DHIS instance fully up and running.