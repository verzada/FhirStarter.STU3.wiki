# Setup of validation

To enable validation the FHIR-server must implement the interface **IFhirStructureDefinitionService**

To disable Validation just let the method GetValidator() return null.

The method GetStructureDefinitions() should return an empty ICollection if you don't want to use StructureDefinitions.

The server **must ** contain one implementation of the interface.

# Viewing structuredefinitions
When using structuredefinitions they will be available both in the metadata (Capabilitystatement) with the address http://hostname/app>/fhir/metadata and also directly using http://hostname>/app/fhir/StructureDefinition/Patient

# Example of implementation of IFhirStructureDefinitionService
      public class FhirStructureDefinitionService : IFhirStructureDefinitionService
      {
        private readonly string _structureDefinitionsFolder = AppDomain.CurrentDomain.BaseDirectory + @"bin\StructureDefinitions";

        public ICollection<StructureDefinition> GetStructureDefinitions()
        {
            var structureDefinitionFiles = Directory.GetFiles(_structureDefinitionsFolder);
            return structureDefinitionFiles.Select(File.ReadAllText).Select(content => new FhirXmlParser().Parse<StructureDefinition>(content)).ToList();
        }

        public Validator GetValidator()
        {
            var enableValidation = ConfigurationManager.AppSettings["EnableValidation"];
            if (enableValidation == null || !Convert.ToBoolean(enableValidation)) return null;
            var coreSource = new CachedResolver(ZipSource.CreateValidationSource());
            var combinedSource = new MultiResolver(GetResourceResolver(), coreSource);
            var settings = new ValidationSettings
            {
                EnableXsdValidation = true,
                GenerateSnapshot = true,
                Trace = true,
                ResourceResolver = combinedSource,
                ResolveExteralReferences = true,
                SkipConstraintValidation = false
            };
            return new Validator(settings);
        }

        private IResourceResolver GetResourceResolver()
        {
            var cachedResolver = new CachedResolver(new DirectorySource(_structureDefinitionsFolder, true));
            return cachedResolver;
        }
    }