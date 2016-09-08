# Values Expressed:
- Personal Information Stewardship
- Transparency

# Design Principles:
- Non-repudiation
- Crypto-Agreements

# Overview

MAP offers a _**user-centric security model**_ based on the principle that individuals are the stewards of their own information and it is they who make the decisions about how and with whom their information is shared. The MAP also supports the principle of transparency. Collaboration, cooperation, and co-creation rely on transparent sharing of information. This creates a natural tension. Each individual is free and empowered by the MAP to find their own balance point between these tensions and they can adjust this balance point over time. 

MAP services deliver information in _cryptographically signed packets_. To extract the information requires an _authenticated identity_ whose signed key must be provided in order to decrypt the information packet. Only authenticated identities that satisfy the _user-managed sharing policies_ are allowed to view the decrypted information. Services that transitively pass information acquired from one service to another service, must pass only the encrypted packet. Access to this information by the new consumer is thus dependent on their own authorizations. This approach also provides a _non-repudiable audit-trail_ of who has accessed the information. 

To simplify administration, all MAP attributes are grouped into **_sharing classes_**. _Agents_ are grouped into _**authorization groups**_. Membership in both _sharing classes_ and _authorization groups_ is predicate-defined. _User-managed sharing policies_ specify what permissions a given _authorization group_ has with respect to a given _sharing class_.

Default _sharing classes_, _authorization groups_ and _sharing policies_ are defined so that users with relatively simple requirements can get reasonable security protections with a minimum of effort and cognitive burden. 

_Sharing policies_ may be roughly grouped into _privacy-based policies_ and _entitlement policies_. They differ in the way that authorization is granted. In _privacy-based policies_, authorization is granted and revoked by individuals based on decisions about the trustworthiness of the requesting party and the sensitivity of the information being shared.

_Entitlement-based policies_ are used to protect the value proposition associated with some content. For example, a _agent_ may need to have purchased a community subscription in order to have access to entitlement-policy protected videos or documents offered by that community. Sharing policies may reference _service agreements_ between the requesting and providing parties (e.g., an agreement created as a result of a subscription purchase). 

Only _privacy-based policies_ are envisioned to be supported in MAP 1.0.


