For each FHIR service (not resource service), a structure needs to be defined for the service to be able to find the profiles of the service. 

```C#
    public interface IFhirStructureDefinitionService
    {
        ICollection<StructureDefinition> GetStructureDefinitions();        
        Validator GetValidator();
    }
```

In each implementation of the resource services, a list of profiles can be retrieved 