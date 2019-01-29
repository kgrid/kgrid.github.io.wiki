## Knowledge Object Implementation Ontology (KOIO)
The Knowledge Object Implementation Ontology (KOIO is a formal, standardized representational framework spanning what exists and is implemented in the form of Knowledge Objects The Knowledge Grid platform has implemented a JSON-LD Knowledge Object structure that is defined by Knowledge Object Implementation Ontology (KOIO).  

The KOIO is defined by KOIO context. In JSON-LD, a context is used to map terms, i.e., properties with associated values in an JSON document, to URLs. A term is a short word that expands to a URL. Terms may be defined as any valid JSON string other than a JSON-LD keyword.

The following outlines the first class entities of the an KOIO

- **Knowledge Object** - is an Information Artifact capable of serving a role as the atomic unit of computable knowledge and therefore comprised of at least one Knowledge Object Implementation. 

- **Knowledge Object Implementation** - an Information Artifact that describes a function instance of the Knowledge Object. 
    - **Implementation Service Specification** is an Information Artifact that describes a computational service that is enabled by a KnowledgeObject
    - **Deployment Specification** a relation that holds between a whole KnowledgeObject and its Deployment Instruction parts
    - **Payload** - Computable Knowledge Resource represented in manner that is machine-interpretable 

### Data Structure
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


