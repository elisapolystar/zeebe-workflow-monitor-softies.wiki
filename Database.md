## Tables

### `process`

| Column | Type | Description |
| --- | --- | --- |
| Key | BIGINT | |
| BpmnProcessId | VARCHAR(50) | |
| Version | INT | |
| Resource | TEXT | |
| Timestamp | BIGINT | |

### `process_instance`

| Column | Type | Description |
| --- | --- | --- |
| ProcessInstanceKey | BIGINT | |
| PartitionID | BIGINT  | |
| ProcessDefinitionKey | BIGINT | |
| BpmnProcessId | VARCHAR(50) | |
| Version | INT | |
| Timestamp | BIGINT | |
| Active | BOOLEAN | |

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