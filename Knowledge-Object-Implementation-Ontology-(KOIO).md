## Knowledge Object Implementation Ontology (KOIO)
The Knowledge Grid platform has implemented a JSON-LD Knowledge Object structure defined by Knowledge Object Implementation Ontology (KOIO). The Knowledge Object Implementation Ontology (KOIO) is a formal, standardized representational framework spanning what exists and is implemented in the form of Knowledge Objects. 
The KOIO is defined by KOIO JSON-LD Context. 

## KOIO Terms
The following outlines the terms and mapping defined in the KOIO

- **Knowledge Object** - is an Information Artifact capable of serving a role as the atomic unit of computable knowledge and therefore comprised of at least one Knowledge Object Implementation. 

- **Knowledge Object Implementation** - an Information Artifact that describes a functional instance of the Knowledge Object. 
    - **Implementation Service Specification** is an Information Artifact that describes a computational service that is enabled by a KnowledgeObject
    - **Implementation Deployment Specification** a relation that holds between a whole KnowledgeObject and its Deployment Instruction parts
    - **Implementation Payload** - Computable Knowledge Resource represented in manner that is machine-interpretable 

### Data Structure
The Hello World KO files structure is depicted below.  The KO is identified by it's NAAN _hello_ and name _world_. See [Name Assigning Authority Number (NAAN) Registry](https://www.cdlib.org/services/uc3/naan_registry.txt) for details.  
- The Knowledge Object is defined by the  metadata.json at the root of the directory structure.
- The Implementation is identified by the v1 directory and is defined by the metatdata.json within the directory
  - The Service and Deployment Specification are defined by _service-specification.yaml_ and _deployment-specification.yaml_ files
  - The payload is the Javascript function defined in the _welcome.js_ file
  
```
├── hello-world
    ├── metadata.json 
    └── v1
        ├── deployment-specification.yaml
        ├── metadata.json 
        ├── service-specification.yaml
        └── welcome.js
```
### Example MetaData
{
  "@id" : "hello-world",
  "@type" : "koio:KnowledgeObject",
  "identifier" : "ark:/hello/world",
  "title" : "Hello World Title",
  "contributors" : "Kgrid Team",
  "description" : "Test Hello World ",
  "keywords" : "test hello world",
  "hasImplementation" : "hello-world/v1",
  "@context" : [ "http://kgrid.org/koio/contexts/knowledgeobject.jsonld" ]
}
```


