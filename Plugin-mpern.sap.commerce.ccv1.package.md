The plugin builds hybris cloud services compliant packages and uses a convention-over-configuration directory layout to
keep the config files as required by the hcs packaging guidelines.

## Configuration

The plugin uses following DSL with these defaults:

```groovy
CCV1 {
    //customerID and projectID define the filename of the package
    customerID = ""
    projectID = project.name
    
    //do you have datahub in your infrastructure? (relevant for the package metadata.properties)
    datahub = false
    //hcs environment names as defined by hcs guidelines.
    environments = ['dev', 'stag', 'prod']
    //Whats your pre-prodiction environment? (relevant for the package metadata.properties)
    preProductionEnvironment = 'stag'
    
    //datahub.war file to use in the package.
    datahubWar = <NO DEFAULT>
    
    //the project binaries to use. these are the default folders for ant production
    platformZip = "hybris/temp/hybris/hybrisServer/hybrisServer-Platform.zip"
    allExtensionsZip = "hybris/temp/hybris/hybrisServer/hybrisServer-AllExtensions.zip"
    
    // where are the configuration files per environment stored?
    configurationFolder = "hcs-configuration"
    // the final package is created here
    distributionFolder = "dist"
    // temp folder used to build the package
    tempFolder = "temp"
}
```

The directory layout for the hybris cloud services environment configuration looks like this:

```
hcs-configuration/
├── common
│   ├── datahub
│   │   └── customer.properties
│   └── hybris
│       ├── customer.app.properties
│       ├── customer.properties
│       └── localextensions.xml
├── <environment>
│   ├── datahub
│   │   └── customer.properties
│   └── hybris
│       ├── customer.app.properties
│       └── customer.properties
```

## Tasks

The plugin defines the following tasks

### `bootstrapHCSConfig`

Creates empty environment config folders, if they don't exist.

It also checks if you use datahub (`hcs.datahub = true`) and provides config folders for the datahub too.

### `buildHCSPackage`

This is where the magic happens.

This task builds a valid hcs deployment package (following the [Deployment Packaging Guidelines](https://help.hybris.com/scc/sid/2a8454bf66a3440daf66e980fd7d7a62.html))

The `metadata.properties` are created based on the information provided in the DSL.

`hcs.platformZip` and `hcs.allExtensionsZip` are included into the package

If the datahub is required (`hcs.datahub = true`) the plugin includes `hcs.datahubWar` into the package, it also makes sure to use the correct file name according to the packaging guidelines.

The environment specific configuration is built with the files and folders in `hcs-configuration`
(you may change the location by using `hcs.configurationFolder` in the DSL)

To prevent duplication of files and configurations across the environments, the final configuration for every environment (as defined in `hcs.environments`) is built as follows:

1. Copy files from `common/hybris` folder into target configuration
1. Create `customer.adm.properties` and `customer.app.properties` by merging the environment-specific configuration with
the configuration provided in the `common/hybris` folder. \
The final properties file is merged in this order:
    1. `common/hybris/customer.properties`
    1. `common/hybris/customer.(adm|app).properties`
    1. `<environment>/hybris/customer.properties`
    1. `<environment>/hybris/customer.(adm|app).properties`

    If any of these files is not present, it is ignored
1. If you need datahub in the package (`hcs.datahub = true`), do more or less the same, but use the folders
   `common/datahub` and `<environment>/datahub` and only generate `customer.properties`



*Note:* Since the environments are defined in the DSL, you do not need to keep empty files / folders around, if there is nothing specific for a given environment.
The package will always generate a configuration folder for every defined environment.
This means that for some projects the `common` folder is enough, if there is nothing environment-specific to configure.

The package name is built using following pattern:

`${hcs.customerID}_${hcs.projectID}_v{project.version}.zip`

If the `hcs.customerID` is empty (default), the plugin omits the `${hs.customerID}_` prefix.

The plugin builds the final package and the required `.md5` checksum file in `dist/`
(you may change that using the DSL property `hcs.distributionFolder`)

#### `cleanTemp`

Cleans temp folder used to assemble the final package (`hcs.temp` in the DSL, default `temp/`)