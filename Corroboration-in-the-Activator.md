
### What do we mean by corroboration?

> Corroborate — transitive verb: to support with evidence or authority;  make more certain (Merriam-Webster)

### Corroborating knowledge in the Library

1. **Am I who I say I am?**  
   - ***ark ids***/versions/dates
   - checksums/signing
   - provenance/chaining of evidence
   - discoverability (or more generally [FAIR](https://www.force11.org/group/fairgroup/fairprinciples) priniples in play.)
   - test/verification suites

2. **What knowledge do I contain?**
   - ***citation of sources*** (for content)
   - ***open source code*** (or at least accessible)
   - linkage to documentation, designs, guidance, etc.
   - test/verification suites

3. **Am I any good?**
   - **organizational and individual ownership**
   - evidence of adoption/use
   - **citation of sources** (for reputation)
   - publication (KOs are peer review-able)
   - linkage to standards/authorities
   - linkage to documentation, designs, guidance, etc.
   - test/verification suites

In the Library we are implementing the supporting metadata and operations to support this view of corroboratio. (The Library also handles other aspects of knowledge management, esp. around discovery and lifecycle.)

### Corroborating the _use_ of knowledge in the Activator

Which are the important bits on the ***knowledge activation*** side of things? 

1. **Am I who I say I am?**  
   - ***ark ids***/versions/dates
   - checksums/signing
   - provenance/chaining of evidence
   - test suites (e.g. verification on installation)

3. **What knowledge do I contain?** (prior from the point of view of ***knowledge activation***)

3. **Am I any good?** (prior from the point of view of ***knowledge activation***)

4. **Am I used correctly? Are my answers valid?**
   - ***knowledge object/response corroboration*** (sufficient KO metadata; KO metadata -> response)
   - request/response corroboration (tracking ids, authentication, timestamps; request metadata -> response)
   - activator corroboration (identification/verification, metadata; activator metadata -> response)
   - quality of service (per object, and for the Activator itself)
      - ***logging of operations***
      - monitoring/tracking errors
      - operational reports/measures like response distribution, traffic
      - periodic/continual self-testing

In the Activator(s) we are implementing the supporting metadata and features to support this view of operational corroboration. 
