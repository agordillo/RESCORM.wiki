When using the RESCORM boilerplate to create an educational application, several properties are available to the React components. This page describes such properties.  

The Quiz application provided as an example in the boilerplate has a Quiz component which is created as follows in the /components/App.jsx file:   

```bash
<Quiz dispatch={this.props.dispatch} user_profile={this.props.user_profile} tracking={this.props.tracking} config={GLOBAL_CONFIG} I18n={I18n} quiz={SAMPLES.quiz_example}/>
``` 
<br>
Next, each of the properties provided to this component is described:   
<br><br>   
  
| Property Name           | Description |
|:-------------|:-------------|
| dispatch        | The dispatcher is passed as a property in order to allow the components to dispatch actions on their own. |
| user_profile | The profile of the user obtained through the SCORM API. See <a href="#user_profile">this table</a> for further details. |
| tracking | Tracking of the user. See <a href="#tracking">this table</a> for further details. |
| config | The global config of the React application. See [this section](https://github.com/agordillo/RESCORM/wiki/Configuration) for further details. |
| I18n | A module that provides internationalization (i18n) support. |

<br>

### <a name="user_profile">User Profile</a>

| Field Name           | Description |
|:-------------|:-------------|
| id | Identifier of the user. |
| name | A string with the name of the user. |
| learner_preference | A hash with the preferences of the user. |
| learner_preference[difficulty] | The difficulty preferred by the user. This parameter, if exists, should be a value from 0 to 10. |

<br>

### <a name="tracking">Tracking</a>

| Field Name           | Description |
|:-------------|:-------------|
| progress_measure | A measure of the progress the learner has made towards completing the application. Further details are available [here](https://github.com/agordillo/RESCORM/wiki/How-to-interact-with-the-SCORM-API-from-the-React-application). |
| score | The learner score or grade for the application. Further details are available [here](https://github.com/agordillo/RESCORM/wiki/How-to-interact-with-the-SCORM-API-from-the-React-application). |
| objectives | A hash with the objectives registered in the application. See [this](https://github.com/agordillo/RESCORM/wiki/How-to-interact-with-the-SCORM-API-from-the-React-application) for further details. |
| finished | A boolean value that indicates whether the application has been finished. |

