### Structure of the Q-Rapids Quality Model

Following common approaches, we defined the Quality Model for the Q-Rapids tool as a hierarchical structure composed of five types of entities, each of them serving a well-defined purpose:
![Excerpt of the generic Q-Rapids Quality Model.](https://ieeexplore.ieee.org/mediastore_new/IEEE/content/media/6287639/8600701/8717997/marti1-2917403-large.gif)
* Strategic Indicator - Quality-related aspect that a company considers relevant for its decision-making processes. It represents an organization-wide goal, e.g., product quality or process performance. A strategic indicator can be influenced by numerous product/process factors. 
* Product/Process Factor - The [attributes of parts of a product/process that are concrete enough to be measured](https://www.sciencedirect.com/science/article/abs/pii/S0950584915000452), e.g., code quality, issue velocity, delivery performance. A product/process factor may be composed of numerous assessed metrics.
* Assessed Metric - Concrete description of how a specific product/process factor is quantified for a specific context, e.g., code duplication, test success.
* Raw Data - Data that comes from different data sources without undergoing any modification, e.g., files, unit tests, pending issues. Typically, this data cannot be decomposed further into smaller units. 
* Data Source - Each of the different tools the companies use for extracting raw data, e.g., SonarQube, Jira, Jenkins, Gerrit.

A detailed Quality Model (i.e., with definitions of all elements and formulas of the assessed metrics) is available [here](https://figshare.com/s/217851eed7ec1da7ab86).

### Configuration of the Q-Rapids Quality Model

The Q-Rapids quality model is implemented in the ["qrapids-eval" component](https://github.com/q-rapids/qrapids-eval#q-rapids-eval-). See:
* [How to set up metrics and factors](https://github.com/q-rapids/qrapids-eval#configuration). The Q-Rapids adopter can either enable/disable metrics and factors defined by default or create new queries (i.e., text files) under the 'projects' folder.
* [How to create a Strategic Indicator](https://github.com/q-rapids/qrapids-dashboard/wiki/How-to-manage-Strategic-Indicators)

If you are interested in how the Q-Rapids companies assess and improve software quality with this Quality Model tool support, you can see this [journal article](http://dx.doi.org/10.1109/ACCESS.2019.2917403)