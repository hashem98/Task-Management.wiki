## First Time Installation
InvoiceQ would install all needed data on startup using :
- ProcessEnum - for all processes in the Enumrator
- Sequence for all classes annotated with @SerialGenerator
- In addition to DML in resources/init folder
>Its important to start the workflow service before the backend, so worklfow would create needed tables with full columns
- configure your settings.xml file to you .m2 folder, then add this repository
```
         <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
         </repository>
```
#### to create new corporate at any point of time :
- you can pass `--sampleEmail=faljabali@invoiceq.com --orgKey=SAPTCO` to the run command , this would create new corporate on startup

## images 
- create pixel.png in attachments folder, this is just single pixel image
- add invoiceq.png under attachments folder
- add nologo.png under attachments folder

## Database connection
We are using MySql as service by Oracle Cloud which is MySql8 compatabile 

# Release and Deployment
## How to build package 
mvn clean package 