
# The IFhirStructureDefinitionService interface
For each FHIR service (not resource service), a structure needs to be defined for the service to be able to find the profiles of the service. In FhirStarter this is done by using the [IFhirStructureDefinitionService](https://github.com/verzada/FhirStarter.STU3/blob/master/src/FhirStarter.Bonfire.STU3/Interface/IFhirStructureDefinitionService.cs).

```C#
    public interface IFhirStructureDefinitionService
    {
        ICollection<StructureDefinition> GetStructureDefinitions();        
        Validator GetValidator();
    }
```

For an example how the interface is used, look at [FhirStructureDefinitionService.cs](https://github.com/verzada/FhirStarter.STU3/blob/master/src/FHIRStarter.Inferno/Structures/FhirStructureDefinitionService.cs). In the example a resource folder is used to store the definitions, it's up to you to decide where you get the profiles as long as the profiles can be transformed to a StructureDefinition object.

## GetStructureDefinitions
Gets a list of available of available definitions from a source

## GetValidator
Retrieves a custom validator which can be activated in [NinjectWebCommon.cs](https://github.com/verzada/FhirStarter.STU3/blob/master/src/FhirStarter.Flare.STU3/App_Start/NinjectWebCommon.cs)

# GetStructureDefinitionNames
In each implementation of a resource service, a list of names of profiles can be retrieved by using the GetStructureDefinitionNames method
```C#
  ICollection<string> GetStructureDefinitionNames();
```
Normally its the resource name used in the service which is returned.

# How to access StructureDefinitions
The url to see a specific StructureDefinition is to use the url 

```
    http://<servicename>/fhir/StructureDefinition/<Resource name>. 
```


