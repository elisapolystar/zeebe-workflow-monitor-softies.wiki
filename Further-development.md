## Missing features

* Finished process instances are not marked as inactive when done.
* Incidents are not marked to their respective process instances when they occur.
* Fetch for all instances of a single process is not done in the backend. Database and frontend functions exist for this. The request the frontend sends for this is: `{"process-instances": "key"}`. The other fetches and answers to the frontends requests in the backend can be found from the `reader()` function in the server.go file.
* BPMN chart is not updated in real-time.
* Compatibility with M1 Macs has not been tested.

## Known bugs


* Backend doesn’t indicate an error when a non-existing instance is requested, which might lead to confusion in the rare occurrence.
* Incidents-view’s rows can be misaligned on smaller screens or on high zoom settings.
* Websocket is not working without using `localhost` within the Docker network and opening an extra port.
* Foreign key constraints to `process_instance` table can cause a race condition where other elements are dropped from table inserts because their process instance key does not exist yet.

## Missing UI features
https://www.figma.com/file/Tm2oeQO6pAq95RDD0E3CmO/Zeebe-workflow-monitor?type=design&node-id=233%3A2&mode=design&t=z15unjN9OFyiqbhA-1

Here is a link to Figma, where you can see all the planned features that didn't get implemented due to lack of time. The prototype can be used by clicking the play button from top right, and then navigating to the pages wanted. All the missing UI features are listed below:

- Clicking instances in processes view or in single process view gets user to filtered instances view.
- Subprocesses, timers and spesific variables can be seen by clicking the BPMN in a single instance view.
- Instances can be seen by clicking the BPMN in a single process view.
- Variables, instances, processes and instances can be searched and filtered.
- processes can be deleted.
- processes, instances and incidents can be sorted in the way user wants.
- Incidents are highlighted in red in a single instance view. While hovering the BPMN user can see more information about the incident.
- In all processes view, user can see if there is any incidents.
- The header is highlighted in blue depending on which page the user is on.
- Show more/show less button in incidents view .
- Empty variables can be exported in a single instance view.

## kafka-go

It was planned to replace the Kafka client library Sarama with the more modern library [kafka-go](https://github.com/segmentio/kafka-go). During refactoring we ran into a strange problem that does not occur with Sarama or Kafka's simple console consumer. During topic consumption, the client ingests small messages that only appear with `kafka-go`. If, for instance, a process `deploy` command is run twice with `zbctl`, the following logs will appear with debug prints:

```
2023-12-13 18:44:01 len key: 30 && len value: 11300 from topic zeebe-process with offset 0
2023-12-13 18:44:01 len key: 30 && len value: 11433 from topic zeebe-deployment with offset 0
2023-12-13 18:44:01 len key: 4 && len value: 6 from topic zeebe-process with offset 1
2023-12-13 18:44:01 len key: 30 && len value: 356 from topic zeebe-deployment with offset 1
2023-12-13 18:44:01 len key: 4 && len value: 6 from topic zeebe-deployment with offset 2
2023-12-13 18:44:02 len key: 30 && len value: 11432 from topic zeebe-deployment with offset 3
2023-12-13 18:44:02 len key: 30 && len value: 356 from topic zeebe-deployment with offset 4
2023-12-13 18:44:02 len key: 4 && len value: 6 from topic zeebe-deployment with offset 5
```

The same debug printing scheme with Sarama would produce same prints except for the short messages which have the lengths of `len key: 4 && len value: 6`. The offsets however would remain same for each message, meaning that some offsets are skipped. For this reason we have suspected that the short messages with `kafka-go` might be commit markers or something similar, but we were not able to confirm this suspicion.

The already implemented code with all of its debug code can be found from the branch `kafka-go`.