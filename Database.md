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
| PartitionID | BIGINT | |
| Position | BIGINT  | |
| Name | VARCHAR(50) | |
| Value | VARCHAR(50) | |
| ProcessInstanceKey | BIGINT | |
| ScopeKey | BIGINT | |

### `job`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | |
| Timestamp | BIGINT  | |
| ProcessInstanceKey | BIGINT | |
| ElementInstanceKey | BIGINT | |
| JobType | VARCHAR(50) | |
| Worker | VARCHAR(50) | |
| Retries | INT | |

### `incident`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | |
| BpmnProcessId | VARCHAR(50) | |
| ProcessInstanceKey | BIGINT | |
| ElementInstanceKey | BIGINT | |
| JobKey | BIGINT | |
| ErrorType | VARCHAR(50) | |
| ErrorMessage | TEXT | |
| Timestamp | BIGINT | |

### `message`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | |
| Name | VARCHAR(50) | |
| CorrelationKey | VARCHAR(50) | |
| MessageId | VARCHAR(50) | |
| Timestamp | BIGINT | |

### `timer`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | |
| Timestamp | BIGINT | |
| ProcessDefinitionKey | BIGINT | |
| ProcessInstanceKey | BIGINT | |
| ElementInstanceKey | BIGINT | |
| TargetElementId | VARCHAR(50) | |
| Duedate | BIGINT | |
| Repetitions | BIGINT | |

### `element`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | |
| ProcessInstanceKey | BIGINT | |
| ProcessDefinitionKey | BIGINT | |
| BpmnProcessId | VARCHAR(50) | |
| ElementId | VARCHAR(50) | |
| BpmnElementType | VARCHAR(50) | |
| Intent | VARCHAR(50) | |