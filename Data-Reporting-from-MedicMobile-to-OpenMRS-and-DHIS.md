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

## Creating Hierarchy

We need to create following elements.

* Data Elements
* Top Level Org
* All necessary Org Units
* Data Sets
* Assign Data Set to Orgs

The above steps are automated. Unzip the script directory and invoke

    ./dataImport.sh DHIS_IP PORT USERNAME PASSWORD

## Install DHIS2 Reporting Module

* This has dependancy on following modules.
1. sdmxhdintegration-0.6.3b1.omod
2. serialization.xstream-0.2.7.omod
3. calculation-1.1.omod
4. htmlwidgets-1.6.7.omod
5. dhisreport-1.1.omod
6. reporting-0.9.4.omod

You can either copy them to $TOMCAT_HOME/.OpenMRS/modules or install them using web interface. All the above modules are located in the /etc/puppet/modules/openmrsmodules directory.


* Open the OpenMRS’  Administration [tab].
* Select “Manage Modules” (below the Modules).
* Browse to modules directory and point to dhisreport module. Click upload and once loaded, the “DHIS2 Reporting Module” will be found in the Manage Modules table.

![](https://raw.githubusercontent.com/cspnanda/medic_openmrs/master/wikiimages/Picture1.png)      
![](https://raw.githubusercontent.com/cspnanda/medic_openmrs/master/wikiimages/Picture2.png)      

Open the OpenMRS’ “Administration” (tab)
Click the “DHIS Reporting Home” under the listed “DHIS2 Reporting Module” or click DHIS2 on navigation bar. You can see the list of available reports in the table along with option to edit and “Post/Preview” them.

If you click on manage module there would be four options available:

* Import/Export report definitions’ “link” - to upload the xml file to create the report definition.      
* Configure DHIS2 connection’s “link” - to set the URL and username/password to access the DHIS2 server.
* Reports’ “link” - to show the available reports;
* Synchronize Reports “link” : To synchronize existing as well as add new reports to the DHIS


* Go to the DHIS2 Reporting Module.  [DHIS2 Reporting Module>Manage module] 
*  Click the “Import/Export report definitions’ “link”.  
* Upload the XML file:
* * Click “Browse” [button].
** Select the xml file to be uploaded.
** Click “Upload” [button]. 
       


B.  Configuring the DHIS2 Connection

1.    Go to the DHIS2 Reporting Module.  [DHIS2 Reporting Module>Manage module] 
2.    Click the “Configure DHIS2 connection”’ “link”.          


3.    Set the connection to the DHIS2 server:
a)	Enter the needed URL, your username and password .
b)	Click “Save” [button] for each.
c)	Do NOT modify the “dhisreport.mandatory” field.

