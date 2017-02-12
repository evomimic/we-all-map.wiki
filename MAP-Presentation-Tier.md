##Values Expressed:

##Design Principles:
* __****Mobile-First****__ -- User experience designs target mobile-devices first, computing devices second. This implies simple, elegant use of screen real-estate and task-oriented flows.
* __****Dynamic UI Generation****__ -- the user experience is dynamically generated at run-time, rather than static html pages or even static forms. 
* __****Ontology-Driven****__ -- An ontology rooted in the core concepts of Holons and Holon Relationships (HRel) allows "reflection" to be used to automatically generate the user experience. The Holon-Ontology is extensible via specialization and aggregation, with explicit control over inheritance, deletion-semantics, cloning-semantics, cardinalities, etc. Visualizers (elaborated below) can be associated at different levels of the specialization holarchy. This allows a highly extensible and easily evolvable user experience. Default visualizers are available for ALL new holons, providing automatic rendering of those holons -- while preserving the ability to create highly specialized, halon-type-specific visualizations.
* __****Separation of Concerns****__ -- Presentation-tier logic focuses solely on user presentation and interaction, not process logic or data management.


##Overview:

MAP adopts a mobile-first
##Overall Structure:
_**Visualizers**_ specify one or more_ ModelInterfaces_ which, collectively, determine the content that the _Visualizer_ can present.
Each _ModelInterface_ is a JSON Schema (RDF Named Graph?) specifying the content that a Holon can generate. The means by which the JSON document conforming to the _ModelInterface_ is generated is encapsulated within the Holon. 

Presentation of Model Content is parametrically driven by Visualizer _Properties_. Visualizer Property values are derived from the following:
•	Default property values specified by the Visualizer
•	Specialization of Visualizers (inheritance hierarchy)
•	Presentation Device Parameters (form factors)
•	Presentation state (e.g., window size)
•	Personalization
•	Locale (country/language)
•	Rules
A _decisionTask_ is used to derive Visualizer Property values.