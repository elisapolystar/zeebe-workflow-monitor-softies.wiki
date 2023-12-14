## Tables

### `process`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | The processes unique key. Known as ProcessDefinitionKey in other tables. |
| BpmnProcessId | VARCHAR(50) | ID of the process as defined in the BPMN file. |
| Version | INT | Processes version. |
| Resource | TEXT | Contains base64 encoded representation of the BPMN file. |
| Timestamp | BIGINT | Time the process was deployed in UNIX time. |

### `process_instance`

| Column | Type | Description |
| --- | --- | --- |
| ProcessInstanceKey | BIGINT | Unique key of the process instance.  |
| PartitionID | BIGINT  | ID of the instances partition. |
| ProcessDefinitionKey | BIGINT | Key of the process from which the instance was created from. |
| BpmnProcessId | VARCHAR(50) | ID of the process from which the instance was created from. |
| Version | INT | Version number of the instance. |
| Timestamp | BIGINT | Time the instance was created in UNIX time. |
| Active | BOOLEAN | Value that tells whether the instance is still active. |

### `variable`

| Column | Type | Description |
| --- | --- | --- |
| PartitionID | BIGINT | ID of the variables Partition |
| Position | BIGINT  | Variables position. |
| Name | VARCHAR(50) | Variables name. |
| Value | VARCHAR(50) | The value of the variable. |
| ProcessInstanceKey | BIGINT | Key of the instance the variable belongs to. |
| ScopeKey | BIGINT | The variables scopeKey. |

### `job`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | Unique key of the job. |
| Timestamp | BIGINT  | Time the job was created in UNIX time. |
| ProcessInstanceKey | BIGINT | Key of the instance the job belongs to. |
| ElementInstanceKey | BIGINT | Key of the element the job belongs to. |
| JobType | VARCHAR(50) | The type of the job. |
| Worker | VARCHAR(50) | Name of the job worker. |
| Retries | INT | How many times the job has been tried. |

### `incident`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | Unique key of an incident. |
| BpmnProcessId | VARCHAR(50) | ID of the process the incident belongs to. |
| ProcessInstanceKey | BIGINT | Key of the instance the incident belongs to. |
| ElementInstanceKey | BIGINT | Key of the element the incient belongs to. |
| JobKey | BIGINT | Key of the job the incident occured in. |
| ErrorType | VARCHAR(50) | The type of the error that occured. |
| ErrorMessage | TEXT | Error message. |
| Timestamp | BIGINT | Time the incident occured in UNIX time. |

### `message`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | Unique key of the message |
| Name | VARCHAR(50) | Name of the message. |
| CorrelationKey | VARCHAR(50) | The messages correlation key. |
| MessageId | VARCHAR(50) | The ID of the message. |
| Timestamp | BIGINT | Time the message was sent in UNIX time. |

### `timer`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | Unique key of the timer. |
| Timestamp | BIGINT | Time the timer was started in UNIX time. |
| ProcessDefinitionKey | BIGINT | Key of the process the timer belongs to. |
| ProcessInstanceKey | BIGINT | Key of the instance the timer belongs to. |
| ElementInstanceKey | BIGINT | Key of the element the timer belongs to. |
| TargetElementId | VARCHAR(50) | ID of the element the timer belongs to. |
| Duedate | BIGINT | Time when timer expires. |
| Repetitions | BIGINT | How many times the timer is repeated. |

### `element`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | Unique key of the element |
| ProcessInstanceKey | BIGINT | Key of the instance the element belongs to. |
| ProcessDefinitionKey | BIGINT | Key of the process the element belongs to. |
| BpmnProcessId | VARCHAR(50) | ID of the process the element belongs to. |
| ElementId | VARCHAR(50) | ID of the element. |
| BpmnElementType | VARCHAR(50) | The type of the element. |
| Intent | VARCHAR(50) | The state of the element. ("ELEMENT_ACTIVATING", "ELEMENT_ACTIVATED", "ELEMENT_COMPLETING" for elements in progress and "ELEMENT_COMPLETED", "SEQUENCE_FLOW_TAKEN" for those that are ready) |