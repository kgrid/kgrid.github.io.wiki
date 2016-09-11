# Persistent ID proposal

## Summary

Proposal for persistent (external) ID generation, management, and use in the knowledge grid, and updates to the knowledge object model in fedora, and the knowledge object model and API in Object Teller front-end, to accommodate.

| The basics |
|---|
| Use ark: ids |
| Use ezid.cdlib.org to mint ids |
| Use fedora internal ids for knowledge objects/containers |
| Use n2t.net as the root name mapping authority (resolver) so that n2t.net/ark:/... redirects to a KO in a K-grid instance |
| Every K-grid instance is an NMA, too, that knows how to map ark: ids to it's own KOs |
| Only one library can "own" an object (the creating library, but can transfer ownership within/between libraries). That's the local URL set as target at ezid. |
| Changing and (re)publishing an existing KO probably requires at least a version change, and may require a new ark: id. More will be revealed. |


| The create/update lifecycle |
|---|
| On creating a knowledge object |
| > create the KO as private |
| > create an ark: id, in the reserved state, via ezid |
| > update the entry at ezid with the KO's local URL (establishes "ownership") |
||
| On updates to the KO |
| > update the local KO |
| > KO should be private/unpublished, otherwise "republish" to the ezid entry with relevant metadata |


| Publishing/unpublishing a KO |
|---|
| On publishing a KO (assuming you are the owner) |
| > update the ezid entry with relevant metadata |
| > update the ezid entry to public (updates n2t.org) |
| > make the KO public in the local library |
|| 
| On unpublishing a KO (assuming you are the owner) |
| > this means the ezid target is you, but beware, others may hold references or have copies, so |
| > mark it unavailable at ezid and add a note as to what happened |
| > make the KO private in the local library |
| > consider letting everyone who uses or has cloned the KO know it's gone (how?) |
  
> Note: there is far more to the publish workflow, this is just the basic id management portion 
  
| Fetching a KO
|---
| If found locally (using the ark: id) return the object
|
| If not found locally,
| > either query n2t.org for a new URL (maybe in some other K-grid instance?) and try to get it
| > or send them on the n2t.org and hope for the best!


| Deleting a KO |
|---|
| First make sure it's unpublished|
||
| If it's never been published |
| > the ark: id is reserved and no one else will be relying on it, so |
| > delete it at ezid |
| > delete it in the K-grid. Bye-bye. |
||
| If it has been published previously and you are not the owner |
| > the ezid target URL is not you, and others may hold references or have copies, so, |
| > delete the KO locally |
| > consider letting everyone who uses your copy the KO know it's gone (how?) |
||
| If it has been published previously and you are the owner |
| > the ezid target is you, but others may still hold references or have copies, so |
| > mark it unavailable at ezid and add a note as to what happened |
| > delete the KO locally |
| > consider letting everyone who uses or has copied the KO know it's gone (how?) |


Transferring ownership of a KO
Update the ezid entry with a new target URL (updates n2t.org)

Here are some examples and [questions and answers](Questions and Answers).
