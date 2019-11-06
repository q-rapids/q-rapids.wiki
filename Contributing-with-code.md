# Naming Protocol

In order to homogenize the components naming, we defined the following rules for the repository names:

* Repositories have the `qrapids-` prefix.
* If the repository name is composed by more than one word, use the character underscore (`_`) to separate the words.
* Repositories have the `-technology` suffix if it is related to a concrete technology. For example, the _qrapids-backlog_ software component is providing the RESTful services to connect the dashboard to the backlog management tool. Q-Rapids needs a specific component for each tool used in the adopter organization. In the current implementation, there are two _qrapids-backlog_ implemented to connect with Jira (`qrapids-backlog-jira`) and OpenProject (`qrapdis-backlog-openproject`).

# Development 

As a generic guidelines for the repository contents:
* All source code repositories should contain a `README.md`
* All source repositories should contain the file `license.txt` with the text of the selected license

As a generic recommendation for managing code, the developers should use at least `master` and `development` branches 
described in gitflow workflow (from www.attassian.com).

![](images/architecture/gitflow.png)

