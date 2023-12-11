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