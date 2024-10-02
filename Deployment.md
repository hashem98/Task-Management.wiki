## How to deploy as windows service
using winsw (https://github.com/winsw/winsw) , to run it as windows service 
1. Create file `InvoiceQBackend.xml` with following details :
```
    <service>
       <id>InvoiceQPortalBackend</id>
       <name>InvoiceQPortalBackend</name>
       <description>InvoiceQ Portal Backend</description>
       <executable>java</executable>
       <arguments>-Xms512m -Xmx2048m -Dfile.encoding=UTF8 -Dspring.profiles.active=prod -jar "%BASE%\InvoiceQ-Portal-Backend-0.0.1-SNAPSHOT.jar"</arguments>
       <logmode>rotate</logmode>
       <serviceaccount>
            <username>NT AUTHORITY\LocalService</username>
       </serviceaccount>
   </service>
```

2. Rename the winsw.exe to `InvoiceQBackend.exe`
3. Place all along with `InvoiceQ-Portal-Backend-0.0.1-SNAPSHOT.jar` in same folder
4. From command run > `InvoiceQBackend install`
5. Start it from windows service folder

-DOCI_LOGGER_IS_ENABLED=true
-DOCI_CONFIG_FILE_PATH=./log-config
-DOCI_SERVICE_NODE_CODE=Portal-Jo-01
-DOCI_LOG_GROUP_OCID=ocid1.loggroup.oc1.eu-frankfurt-1.amaaaaaah3frkiia5xqgj4blgfbxygmpbj4643ounkh5c4xjuc22tjdoxobq


### Environment Variables :
````
INVOICEQ_DB_CONNECTION=localhost:3306;
INVOICEQ_DB_USERNAME=root;
INVOICEQ_DB_PASSWORD=123;
WORKFLOW_URI=http://localhost:8083;
INVOICEQ_HOME=/Users/fadialjabali;
ZATCA_SERVICE_URI=;
EDAAT_SERVICE_URI=;
EGYPT_SERVICE_URI=;
EFAWATEERCOM_SERVICE_URI=;
CYBER_SOURCE_SERVICE_URI=;
PORTAL_LOG_HOME=/Users/fadialjabali/logs;
CUSTOMER_ORG_PREFIX=CG;
TEMP_ORG_PREFIX=TG;
INVOICEQ_DEPLOYMENT_REGION=S;
INVOICEQ_LOGO_PATH=/Users/fadialjabali/logo;
INVOICEQ_INVOICES_PATH=/Users/fadialjabali/invoices;
INVOICEQ_PROCUREMENT_PATH=/Users/fadialjabali/proc;
INVOCIEQ_BASE_URL=http://localhost:8080;
INVOICEQ_EMAIL_ENABLED=false;
uncEnabled=false;
unc_domain=;
unc_path=;
unc_username=;
unc_password=;
unc_share=;
unc_folder=;
INVOICEQ_DB_NAME=invoiceq_prodk3
INVOCIEQ_DIRECT_LINK_URL=http://localhost:4200/t/download
DIRECT_LINK_ENABLED=false
NODE_CODE=portal-01/02/03..etc
INVOICEQ_INVOICES_WRITER_PATH
NOTIFY_SCHEDULER_ENABLED
INVOICEQ_ASYNC_REPORTS_PATH
MUILTI_INVOICES_PATHS    // for default you can use same as invoice path
````
**install new version of the jar , just replace it and make sure it have same name then restart windows service .**

**We are using SSL Termination**
https://www.ateam-oracle.com/load-balancing-ssl-traffic-in-oci
* In Sequence Upload the Star , ValidationSecure and the private key 
* Update listner to use the new certificate

**http trafic forwarded to https**
`2 listeners` 
1. listen to 443 port ,
2. listen to 80 with rule set that forwards all traffic to https ,  port=443
 
 
### Oracle Cloud - Networking 
1. From instance -> firewall -> add inbound traffic by port
2. Oracle Cloud / Load Balancer / Backendsets -> add new backend with health check (http)
3. Update Oracle Cloud / Load Balancer / path route set
4. we may need to update the VCN , by open the port over 10.0.0.0/24 ???  

## Integration Fields Directories
In InvoiceQ Home, 3 folders should be created 
1. customer
2. product
3. profile
Each folder should contain text file with integration target name includes the json body of custom integration fields
.

- Add the following repository to your settings.xml file in .m2 to use invoiceq-utils -in the repositories tag-:

```
                <repository>
                    <id>github</id>
                    <url>https://maven.pkg.github.com/invoiceq/invoiceq-utils</url>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </repository>
```
 