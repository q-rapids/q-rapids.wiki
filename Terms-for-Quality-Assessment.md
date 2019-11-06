[[SDM Ontology]] > **Quality Assessment** package

|Term | Description | Examples |
| ---- | ----------- | -------- | 
| Aggregation | An Aggregation is used to aggregate values of other measures | |
| Data Source | A data source contains information to calculate metrics related to the software product or process | SonarQube, SVN, or Jenkings |
| Entity | An entity is used to model a part that a software product and its environment consist of (e.g., code, requirements, architecture, any kind of development artefact and its parts). This also includes resources that are required during the development or use of the product, like, software developers or other stakeholders.| source code, automated tests |
| Factor | A factor constitutes a property of either the software product (or part of it) or the software process that is related to the product's quality. A factor is always defined in a way that it is possible to determine the degree to which it is present in the product. To indicate that a factor refers to a certain part of the product, the environment of the product or to a resource, the “characterizes” relationship is used to state an entity. | Code Quality, Testing Status" | 
| Instrument | An instrument is used to determine the value (of the measure) directly using an external tool or a manual assessment (comparable to a sensor) | |
| Metric | A metric defines how a specific attribute of an entity is measured and therefore it provides a means to quantify factors that characterize this entity (or a related one). The measurement can be done by using various techniques (by a manual or tool-based instrument as well as by an aggregation of results of refining measures). | Lines of Code, Number of Architecture Violations, Number of passed test |
| Process Factor (is-a Factor) | A process factor constitutes a property of the software development process | productivity | 
| Product Factor (is-a Factor) | A product factor constitutes a property of a software product (or part of it) | Testing Status, Code Quality|
| Quality Alert | An alert that is informing that there is a problem with the assessment of some quality model element (i.e. the assessment is below a threshold) | Code Quality assessment is 0.4 when the threshold is 0.5 |
| Quality Factor (is-a Factor) | A quality factor constitutes a property of the software product | Reliability,  Maintainability |
| Quality Model | A systematic approach for modelling quality requirements, analysing and monitoring quality and directing quality improvement measures ||
| Quality Model Element | Each element of a quality model | |
