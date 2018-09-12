# CoreMedia LiveContext: Custom eCommerce Integration for Magento

## Description

This module is a guide to integrating CoreMedia LiveContext with Magento Commerce system. For more information, see the repository README.

This document is a walk-through to install CoreMedia LiveContext with the Magento extension in this repository. 

## Documentation

### Workspace

Magento will be integrated with the Live Context3 Workspace. Download or clone the workspace from the [Github repository](https://github.com/coremedia-contributions/dxp-blueprint).

Clone the public repository with the Magento Extension and Magento deployment scripts into the current workspace. 

You should have the following active profiles in your .m2/settings. 

```
     <activeProfiles>
        <activeProfile>snapshots</activeProfile>
	<activeProfile>contributions</activeProfile>
	<activeProfile>default</activeProfile> 
    </activeProfiles>
```
using the CAE configuration as follows: 

This extension works as-is for CoreMedia LiveContext SAP Hybris installations works and for IBM Websphere Commerce installations if the IBM components in the workspace are disabled.
Refer to [this link](https://documentation.coremedia.com/livecontext-3-for-ibm-wcs/artifacts/1707/webhelp/coremedia-en/content/projectExtensions.html) to check how to disable extensions using the Coremedia Extension Tool. 

The extension tool can be downloaded from the Maven repository:
Run this command from `/path/to/workspace/workspace-configuration/extension/`. 

```
mvn dependency:copy \
 -Dartifact=com.coremedia.tools.extensions:extensions:1.6:jar:all \
-DlocalRepositoryDirectory=extensions-tool \
-Dtransitive=false \
-DoutputDirectory=tool \
-Dmdep.stripVersion=true \
-Dmdep.stripClassifier=true
```

Once you have the tool, make changes in the `/path/to/workspace/workspace-configuration/extensions/managed-extensions.txt`, add magento in the file. Now run the tool with the following command from the same path. In case you get an error the tool cannot be found, verify the name of the tool in the tools folder in the same directory. 

```
java -jar tool/extensions-all.jar --task synchronize --extension-config-file extension-config.properties --task-input-file managed-extensions.txt
```

Now the workspace should contain the magento extension and deployment scripts for magento. 

Once the workspace is ready do a mvn install on the workspace.

```
mvn clean install -DskipTests -T 2C
```

### Deploying on the machine

Copy the deployment archive to the target machine and deploy the CMS on the machine. Keep a note on the following things

Edit the `/var/tmp/deploy/chef-repo/nodes/lc3-magento-single.json`

- hostname : name of your host

- configure livecontext magento according to your installation

The pre-requisites for the machine are specified in the deployment guide. 

Deploy using option Development and lc3-magento-single.json.

A sample lc3-magento-single.json is given below

```
{
  "blueprint": {
    "hostname": "livecontext-magento-box",
    "loopback_hostname": "localhost",
    "maven_repository_url": "file://localhost/tmp/maven-repo",
    "tomcat": {
      "java_home": "/usr/lib/jvm/java"
    },
    "tools": {
      "java_home": "/usr/lib/jvm/java"
    },
    "webapps":{
      "content-management-server": {
        "application.properties": {
          "cap.server.license": "properties/corem/license.zip"
        }
      },
      "master-live-server": {
        "application.properties": {
          "cap.server.license": "properties/corem/license.zip"
        }
      }
    },
    "livecontext":{
      "magento": {
        "host": "192.xxx.xxx.xx",
        "user": "admin",
        "password": "*********",
        "basePath": "/rest",
        "admin_uri": "/admin_xxx", //Give your admin_uri
        "application.properties": {
          "livecontext.cookie.domain": ".DOMAIN"
        }
      }

    },
    "dev": {
      "content": {
        "content_zip": "file://localhost/tmp/content-users.zip"
      }
    }
  },
  "run_list": [
    "recipe[java_se]",
    "role[mysql]",
    "role[mongodb]",
    "role[lc3-magento-config]",
    "role[solr]",
    "role[management]",
    "role[publication]",
    "role[preview]",
    "role[preview-proxy]",
    "role[lc3-magento-preview-proxy]",
    "role[studio]",
    "role[studio-proxy]",
    "role[delivery]",
    "role[lc3-magento-delivery-proxy]",
    "recipe[blueprint-lc3-magento::overview]",
    "recipe[blueprint-lc3-magento::test-data-config]",
    "recipe[blueprint-dev-tooling::content]"
  ]
}
```


### Importing Content

Navigate to folder  `C:\app\GitRepo\dxp8-blueprint\modules\cmd-tools\cms-tools-application\target\cms-tools\bin` and run the folowing command. Replace the 'url' with the url of your machine. Use sh cm command for linux machines and cm64 for Windows machine.

```
cm64 serverimport -u admin -p admin --url http://ip-of-machine/coremedia/ior --bloburl http://storage.coremedia.vm/cms/blueprint/test-data/blobs/ --verbose -r "<BLUEPRINT_WORKSPACE_FOLDER>/blueprint/modules/extensions/magento/test-data/content"
```

Now you can verify the deployment by checking the Studio and have the following library structure. 

![Studio with Magento](https://confluence.coremedia.com/download/attachments/92538327/image2017-8-11%2016%3A2%3A21.png?version=1&modificationDate=1502460141742&api=v2)

Other useful links

[https://documentation.coremedia.com/livecontext-3-for-ibm-wcs/artifacts/1707/webhelp/coremedia-en/content/Prerequisites.html](https://documentation.coremedia.com/livecontext-3-for-ibm-wcs/artifacts/1707/webhelp/coremedia-en/content/Prerequisites.html)


[https://documentation.coremedia.com/livecontext-3-for-ibm-wcs/artifacts/1707/webhelp/coremedia-en/content/Quickstart.html](https://documentation.coremedia.com/livecontext-3-for-ibm-wcs/artifacts/1707/webhelp/coremedia-en/content/Quickstart.html)


[Magento Installation with CoreMedia Widget](https://github.com/CoreMedia/coremedia-magento-integration/wiki/Magento-Installation)