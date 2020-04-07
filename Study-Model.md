# Study model

Purpose of this page is to describe the study data model, workflows and methods supported by the study engine.

## Participant state
The participant state describes the currently relevant information about the participant, such as what surveys are assigned or (if applicable) previous responses to certain questions. At triggered events, this state can help determine the next actions to perform and how to update the state.


## Database structure
Study relevant data will be stored in an instance specific database:

`<DB Prefix><instance ID>_studyDB`

**Global collections:**
- `study_infos`: this collection collects infos about every study in the instance. In the system, a study will be identified by the `studyKey`, a user-defined, unique study identifier. The following documents for each study  are stored here: <br> 1) `secret_key`: secretKey for ID hashing <br> 2) `props`: user defined, human readable infos, like name, description etc. <br>3) `configs`: configuration how to study should run - decision tree for actions.

**Study specific collections**: Collection names for collections belonging only to a specific study start with the `studyKey`.
- `<studyKey>_participants`: current state of each participant, where they are in the study, assigned surveys etc. is stored here.
- `<studyKey>_surveys`: a copy of each survey used in the study is stored here. Also the rules for generating the survey context and prefill list are in this collection. (The survey object can store different versions as well - version control is a different topic - todo: add ref here when documented.)
- `<studyKey>_messageBoard`: store commands and messages for participants, that the system can poll them by the user id.
- `<studyKey>_surveyResponses`: submitted survey responses are stored in this collection.