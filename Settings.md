For the latest settings, check out the [web.config](https://github.com/verzada/FhirStarter.STU3/blob/master/src/FHIRStarter.Inferno.Template/Web.config) for FHIRStarter.Inferno.Template 

```XML      
        <appSettings>
           <add key="FhirPublisher" value=""/>
           <add key="FhirDescription" value=""/>
           <add key="MockupEnabled" value=""/>
           <add key="OverrideValidationIsAllowed" value="true"/>
           <add key="FhirServiceAssemblies" value="FHIRStarter.Inferno.Template"/>
           <add key="ShowStacktraceInOperationOutcome" value="false"/>
           <add key="AddResourceResultToIssue" value="true"/>
        </appSettings>
```

## Settings explained 

### FhirPublisher (optional)
Used in the metadata description. If the setting is not set, a warning will be written in the metadata header.

### FhirDescription (optional)
Used in the metadata description. If not the setting is not set or available, a warning will be written in the metadata header.

### MockupEnabled (optional)
A setting available to turn off and on mockups via ConfigurationManager.AppSettings.
Value can be **true** or **false**.

### OverrideValidationIsAllowed (optional)
A setting available to turn off the validation, especially usefull during a testing phase when the data might be incomplete and will not let the consumer see what's wrong.

In the web.config the value can be either **true** or **false**.

In the web browser the url must contain &validation=off or ?validation=off to turn off the validation

### FhirServiceAssemblies (mandatory)
To enable your FHIR services, you have to add the name of your dll. Otherwise, your service won't start.

### ShowStacktraceInOperationOutcome (optional)
Adds the StackTrace in the OperationOutcome response. 

### AddResourceResultToIssue (optional)
If validation fails, by setting this option to true, the response that fails will be returned. Note that the whole Bundle with all of the Resources are returned.