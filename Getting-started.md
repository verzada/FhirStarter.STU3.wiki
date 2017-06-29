# How to get started with creating a FHIR web service

## Some basic information first
Before I start explaining how you create a FHIR web service, you need to know about the structure in FhirStarter.
 
|Name of the library | Explaination |
|--------------------|--------------|
|**FhirStarter.Bonfire.STU3**| The Bonfire project is the main library. It is the core library which 99% of the logic lies in.|
|**FhirStarter.Flare.STU3** | The Flare project contains only the global.asax and global.asax.cs file plus a xslt to render results to html. |
|**Spark.Engine**| The Spark.Engine code was originally in FhirStarter.Bonfire, but is now a separated library. |
|**FhirStarter.Inferno** | The Inferno project runs the FHIR service. This service references the Bonfire and Flare project directly for debugging purposes |
|**Fhirstarter.Inferno.Template** | The Inferno.Template project references the nuget packages from nuget.org, and can be used as a starting project for new FHIR projects since all the basic necessities are present in the template project.|


A FhirStarter service is based on the [IFhirService](https://github.com/verzada/FhirStarter.STU3/blob/master/src/FhirStarter.Bonfire.STU3/Interface/IFhirService.cs) interface. It contains all the necessary methods which the [FhirController](https://github.com/verzada/FhirStarter.STU3/blob/master/src/FhirStarter.Flare.STU3/Controllers/FhirController.cs) needs to access when receiving a request.

The FhirController is using ninject to create instances of IFhirServices, so you can have as many services as you want, but the resource in each service must be unique. So you can't for example have two Patient services in the same Inferno project. 

## How to get a head with FhirStarter
Since most of the logic to handle FHIR is in the Bonfire project, the only thing needed to get things running is to copy the FhirStarter.Inferno.Template project and put it in your FHIR solution. This way you also ensure you get the updated nuget packages which are accessible through nuget.org

It is preferable to change the Inferno.Template project (assembly and all) to something more easily associative with what the service is supposed to do. For example, PatientRegistry if the Inferno service is just getting patients from a registry. 

## Understanding the IFhirService interface

The service is a simple example of how the code can work.
Basicly ninject expects to find classes which uses IFhirService and adds them to a pool of available services which can be accessed through http://<domain/fhir/<Resource> 

When you create your own new service, you'll find it rather empty

```C#
using System;
using System.Collections.Generic;
using System.Net.Http;
using FhirStarter.Bonfire.STU3.Interface;
using Hl7.Fhir.Model;
using Hl7.Fhir.Rest;
using Spark.Engine.Core;

namespace FhirStarter.Inferno.Services
{
    public class ResourceService:IFhirService
    {
        public List<string> GetSupportedResources()
        {
            throw new NotImplementedException();
        }

        public string GetServiceResourceReference()
        {
            throw new NotImplementedException();
        }

        public List<ModelInfo.SearchParamDefinition> SearchParameters()
        {
            throw new NotImplementedException();
        }

        public OperationDefinition GetOperationDefinition()
        {
            throw new NotImplementedException();
        }

        public HttpResponseMessage Create(IKey key, Resource resource)
        {
            throw new NotImplementedException();
        }

        public Base Read(SearchParams searchParams)
        {
            throw new NotImplementedException();
        }

        public Base Read(string id)
        {
            throw new NotImplementedException();
        }

        public HttpResponseMessage Update(IKey key, Resource resource)
        {
            throw new NotImplementedException();
        }

        public HttpResponseMessage Delete(IKey key)
        {
            throw new NotImplementedException();
        }
    }
}
```

## GetSupportedResources and GetServiceResourceReference

```C#
 public List<string> GetSupportedResources()
 {
   return new List<string> {nameof(<ResourceName>)};
 }
```

```C#
 public string GetServiceResourceReference()
 {
   return nameof(<ResourceName>);
 }
```

```C#
 public string GetServiceResourceReference()
 {
   return "<customSearchName>";
 }
```

These methods requires at least one reference to a FHIR Resource so the FHIRController can identify the service which the request is directed to. The recommmended approach is to return nameof(<ResourceName>) unless you are creating an CustomQuery search.

## CapabilityStatement - todo - undergoing changes

### SearchParameters

### GetOperationDefinition

# CRUD 

### Create

### Read

### Update

### Delete

# Lacking interfaces