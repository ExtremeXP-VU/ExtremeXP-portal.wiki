![Alt text](http://extremexp.eu/wp-content/uploads/2023/04/logo-crop.png)

Welcome to the online documentation of the ExtremeXP framework, developed within the [ExtremeXP EU project](http://extremexp.eu). 

Here is a list of already developed components: 

### ExtremeXP Portal
* Description: Single access point for the different core services of the ExtremeXP framework.
* Link: http://145.108.225.19:7001
* Credentials: user: "test", password: "test" (or register a new user via the _Register_ tab)

### DSL Editor
* Description: Online textual editor for creating experiment specifications in the Domain-Specific Language (DSL) of ExtremeXP.
* Access: https://ide.expvis.smartarch.cz/?folder=/home/user/workspace
* Credentials: Password: "xxp-cuni"

### Visualization Dashboard
* Description: Single page for visualizing results from ExtremeXP experiments, including visualizing metrics of workflows in an experiment, comparing workflows within an experiment, comparing experiments with each other, and viewing explainability results.
* Access: https://extreme-viz.pulsar.imsi.athenarc.gr/ideko
* Credentials: None needed (for now at least)

### Data abstraction layer
* Description: The data abstraction layer API stores, retrieves, and queries ExtremeXP workflows. The API endpoints are designed for use by the ExtremeXP engine and visualization modules. To access the API, include an access token in the request header as a key-value pair: 

    ```json
       "access-token": "<YOUR API ACCESS TOKEN>"
    ```
    
    The base URL for all API requests is: https://api.expvis.smartarch.cz/api/
    
    For complete API documentation and detailed usage instructions, visit https://documenter.getpostman.com/view/37096355/2sA3sAio7d

* Access: Once the credential is received, visit this page: https://expvis.smartarch.cz/login, and then go to `Account` / `API` / `Generate access-token` to have the access-token.
* Credentials: to receive a username and password, contact Milad Abdullah (CUNI) at [milad.abdullah@matfyz.cuni.cz](mailto:milad.abdullah@matfyz.cuni.cz)
