The [IFhirService](https://github.com/verzada/FhirStarter.STU3/blob/master/src/FhirStarter.Bonfire.STU3/Interface/IFhirService.cs) interface is our way of exposing a FHIR service. We've removed lots of the methods that were originally with the [FhirController](https://github.com/furore-fhir/spark/blob/master/src/Spark/Controllers/FhirController.cs) in Furores [Spark](https://github.com/furore-fhir/spark), the reason why we've done it is due to the fact that we don't have systems which supports everything in the FHIR standard. Eventhough the FHIR standard gives you lots of options for exposing data, the backend will always limit what is possible, therefore we've stuck with the basic CRUD methods as well as the CapabilityStatement methods.

We'll add the methods if there are any requests for it though.

`public interface IFhirService`
`{`
   `// The name of the Resource you can query (earlier called GetAlias)`
   `string GetServiceResourceReference();`

   `CapabilityStatement.RestComponent GetRestDefinition();`

   `OperationDefinition GetOperationDefinition();`

  `// CRUD`
  `HttpResponseMessage Create(IKey key, Resource resource);`
  `Base Read(SearchParams searchParams);`
  `Base Read(string id);`
  `HttpResponseMessage Update(IKey key, Resource resource);`
  `HttpResponseMessage Delete(IKey key);`

  `HttpResponseMessage Patch(IKey key, Resource resource);`
`}`
