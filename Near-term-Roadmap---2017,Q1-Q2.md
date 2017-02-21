## Execution Stacks

### Goals
- Python stack only
- feature freeze
- prioritize MIHIN needs and fixes

### Effort
- General - add/update documentation, establish public test instance of ex. stack., write up execution model

- Finalize API - clean up REST API, wrap returns in metadata (timestamp, object signature, provenance, etc.), handle errors with standard HTTP status/messages

- Finalize deployment model - WAR vs. JAR, eternalize configuration, add sensible defaults, deployment documentation, test data scripts

- Finalize I/O spec - update naming (e.g. i/o "..spec" not "..message"), add new types (map, list, raw), enhance output spec with multiple values, collections, object, etc., possibly move toward json-schema for execution model (derived from rdf ko model?)

- Finalize `shelf` API and operation - save/fetch more metadata, fix refresh, handle transience/load use cases in non-persistent environments.

## Open Sourcing the Platform

### Goals
- Web presence in line with similar large-scale, public projects
- Release management and product lifecycle in place
- Information management strategic/tactical in place (roles, tools, etc.)
