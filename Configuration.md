The RESCORM boilerplate provides two configuration files placed at the _/config_ folder: _config.js_ and _config_lms.js_.  
The _/config/config.js_ file defines the configuration for the application while the _/config/config_lms.js_ file defines the configuration for the SCORM-compliant environments in which the application is loaded on http://localhost:8080/scorm2004.html (SCORM 2004) or http://localhost:8080/scorm12.html (SCORM 1.2).  

# Configuration
  1. <a href="#app_config">Application configuration: config.js</a>
  2. <a href="#lms_config">Configuration of the SCORM-compliant environments: config_lms.js</a>
  
<br>

# <a name="app_config">Application configuration: config.js</a>

This file contains two main blocks of settings: "dev" and "production". The settings inside the dev block will only be applied for development while the production settings will be used in the production build of the application (generated with the 'npm run production' or 'npm run scorm_package' commands).   
  
In the following table, all possible settings are described:  

| Key           | Description |
|:-------------|:-------------|
| debug        | If true, debugging will be enabled. |
| debug_scorm_api | If true (and debug is enabled), debugging of the SCORM API included in the application will be enabled. |
| debug_scorm_api_window | If true (and debug_scorm_api is enabled), logs of the SCORM API included in the application will be shown in a window. |

<br>

# <a name="lms_config">Configuration of the SCORM-compliant environments: config_lms.js</a>

This file contains two main blocks of settings: "scorm2004" and "scorm12". The settings inside the "scorm2004" block will be applied to the  SCORM 2004 compliant environment (http://localhost:8080/scorm2004.html) and the settings inside the "scorm12" block will be applied to the  SCORM 1.2 compliant environment (http://localhost:8080/scorm12.html).   

In the following table, all possible settings are described:  

| Key           | Description |
|:-------------|:-------------|
| learner_preference | . |
| learner_preference[_children] | . |