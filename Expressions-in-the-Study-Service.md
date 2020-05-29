# Expressions in the Study-Service
These expressions are currently supported by the study engine.
In the study-engine, expressions are evaluated with a context, containing, one participant state and the currently submitted responses (if any). 

***

### hasStudyStatus
Compare a participant state's `studyStatus` (e.g. "active") with a specified status value. 

**Arguments**:
* `statusArg: <ExpressionArg.str>`: status value the participant state is checked for. 

Example: `data: [ { str: 'active' } ]`

**Returns**:
Boolean value. True if `studyStatus` is equal to `statusArg` as a string.

***

### lastSubmissionDateOlderThan
Check if the last time a participant submitted a survey (stored key-wise for each), is older than the specified time interval in seconds.
If survey with specified key was never submitted yet, should return false.

**Arguments**:
* `minAge: <ExpressionArg.num>`: minimum elapsed time in seconds. Last submission timestamp should be smaller than timestamp from now minus `minAge`. 
* `response item key: <ExpressionArg.str>`: (optional) specify a surveyKey this should be checked for. If not defined, all survey submissions has to be older than the specified time. 

Example: 

`data: [ { dtype: 'num', num: 579600 }, { str: 'weekly' } ]` 

`data: [ { dtype: 'num', num: 579600 }]` 

**Returns**:
Boolean value.