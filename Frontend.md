# Frontend Wiki

## Project Overview

The frontend is built to display data of different processes, instances and incidents stored in the database. The frontend responds to user inputs by fetching the data from backend using a WebSocket connection. 

## Technology Stack

- **TypeScript:** Version 4.9.5
- **React:** Version 18.2.0
- **bpmn-visualization:** Version 0.42.0

## Architecture

### index

Once frontend is started the run starts in the index.js file. In index file the React root is created which is used to display our frontend. Once the root is created the root.render calls for Header component to be rendered as well the App component to be run. 

### Header 

The Header component is used to display the project logo and name.

### App

The App component is used to establish and set the WebSocket connection to the backend. Once the *WebSocket* connects, we send a request for all processes to the backend (the backends response to this request is caught and handled in the NavBar component). 

In the return statement the div with class name *"content"* can be used to display our components. The content to render can be set using the setContent in the components it is passed to. All components other than Header and NavBar are set here.

Also in the return statement the NavBar component is called. The current WebSocket connection and setContent are passed to the NavBar as props.

### NavBar

The NavBar component is responsible for the render of the navigation bar that is used to navigate the main views of our frontend. The main views being *Processes*, *Instances* and *Incidents*. Once one of these views is clicked, a request for all of the cases of its kind is sent from a fetch function that is defined for each. 

The backends response to the the requests is handled using useEffect hook where event listener for incoming messages is set up. The type field of the response defines which of the views is rendered next. The response types and the view that it renders are in the table below. The "data" JSON object is passed to the component to be rendered.

 | Request | Response type | Rendered view | 
|:---------:|:---------:|:----------:|
| { "process": "" } | all-processes | Processes | 
| { "instance": "" } | all-instances | Instances |
| { "incident": "" } | all-Incidents | Incidents |  

### Processes

The processes component is responsible for the render of processes view. Process view renders the *Process Definition Key*, *BPMN process id*, *Number of Instances*, *Version* and *Timestamp* of each process in the database. The processes data is given to the component as a prop called "processes". The prop is a string that is then parsed to a JSON before rendering.

**When** the Process Definition Key of a process is clicked, a request for additional data of the process is sent to the backend with the fetchBpmn function.

**When** the number of instance of a process is clicked a request for all instances of the process is sent to the backend via the fetchInstancesForProcess function. Although the response for this request hasn't been implemented in the backend.

**Responses** from the backend are handled using useEffect hook where event listener for incoming messages is set up. The type field of each message is checked and the next render is set with setContent accordingly. The response types and the view each type renders are in the table below.

 | Request | Response type | Rendered view | 
|:---------:|:---------:|:----------:|
| { "process": "processDefinitionKey" } | process | BPMNView (ErrorView if process wasnt found) | 
| { "process-instances": "processDefinitionKey" } | instances-for-process (NOT IMPLEMENTED IN THE BACKEND)| Instances |

### Instances

The instances component is responsible for the render of instances view. Instance view renders the **Process Instance Key**, **BPMN Process Id**, **Active state**, **Timestamp** and **Process Definition Key** of every instance in the database. The instance data is given to the component as a prop called "instances". The prop is a string that is then parsed to a JSON before rendering. Frontend is also ready to use this view to show each instance of a process, but this is yet to be implemented on the backend. 

**When** the Process Instance Key of an instance is clicked, a request for additional data of the instance is sent to the backend with the fetchInstance function.

**When** the Process Definition Key of an instance is clicked, a request for the data of the process is sent to the backend with the fetchBpmn function.

**Responses** from the backend are handled using useEffect hook where event listener for incoming messages is set up. The type field of each message is checked and the next render is set with setContent accordingly. The response types and the view each type renders are in the table below.

 | Request | Response type | Rendered view | 
|:---------:|:---------:|:----------:|
| { "instance": "processInstanceKey" } | instance | Instanceview | 
| { "process": "processDefinitionKey" } | process (recieved in Processes) | BPMNView (ErrorView if process wasnt found) |

### Incidents

The incidents component is responsible for the render of incidents view. Incidents view renders the **Process Instance Key**, **BPMN process id**, **Error code**, **Timestamp** and the **Error message** of all incidents in the database. The incident data is given to the component as a prop called "incidents". The prop is a string that is then parsed to a JSON before rendering.

**When** the Process Instance Key of an incident is clicked, a request for the data of the instance is sent to the backend with the fetchInstance function.

**Responses** from the backend are handled using useEffect hook where event listener for incoming messages is set up. The type field of each message is checked and the next render is set with setContent accordingly. The response types and the view each type renders are in the table below.

| Request | Response type | Rendered view | 
|:---------:|:---------:|:----------:|
| { "instance": "processInstanceKey" } | instance | Instanceview | 

### BPMNView

The BPMNView is responsible for the render of a single process, which user chooses by clicking the Process Definition Key in processes view. When the key is clicked, backend sends a message with key, id, version, timestamp, number of instances ans a resource code. The resource code comes as base64 encoded string, and is changed to XML in this view using atob. The xml is then displayed as BPMN using BpmnVisualization library. That library was chosen for the render, because with that an interactive BPMN can be implemented. In BPMNView there is used the interactivity already, making the box info to come while hovering the BPMN. That is not so useful info, but can be utilized when developing more functionalities. That was a test to see how bpmnVisualization works.

In addition of rendering the BPMN, BPMNView also shows Process Definition Key, Version of the process and number of instances the process has. BpmnProcessId is displayed as a header on top of the BPMN.

### Instanceview

The Instanceview is responsible for the render of a single instance, which user chooses by clicking the Process Instance Key in instances view. The display of the BPMN works the same way as in BPMNView. Instanceview also shows the execution path of chosen instance. It is implemented with coloring all the elements green that comes with intent "element_completed" or "sequence_flow_taken". The coloring is done with bpmnVisualization library. This view goes also through all the variables of a single instance and shows the name and value of them.

### ErrorDisplay

The ErrorDisplay is responsible for the render of error messages received from the backend. Error view only renders the **Error message**. As of now the only error message implemented in the backend is for a missing process (matching process for the Process Definition Key was not found). Frontend is ready for error messages from fetching instances as well. The error data is given to the component as a prop called "errorData". The prop is a string that is then parsed to a JSON before rendering.

## WebSocket Communication


### Why WebSocket

The frontend-backend communication is handled with WebSocket. WebSocket was chosen as it would enable communication both ways. This could be utilized in for example updating the instances in "real-time". However we ran out of time before this could be achieved.

### Implementation briefly

The WebSocket connection is established in App component. From there it is passed on to NavBar and passed on to other components that need it. Currently the connection is used like a traditional request based frontend-backend connection as only frontend initializes communication. Frontend sends requests to backend in formats seen in tables above.


### WebSocket improvements

Backend initialized communication: backend could notify frontend of new data.
Centralize where messages from backend are handled in frontend code: currently the event listeners are spread out through the components.

## Project Structure

In the frontend directory you can find the configuration files. The code is stored in the src folder. In the root of the src folder you can find index file and App component as well as components folder. The components folder contains all the rendered components. The css files for the rendered components are found in the component styles folder. We didn't spend much time on the looks of the frontend by choice and more so focused on the functionalities.

## Improvement/further development

Loading screen/icon: I imagine the frontend might seem kind of unresponsive with big transfers of data when nothing happens until data is received from backend.

Websocket improvements discussed in WebSocket section. 

Search bar/ filtering: for the application to be usable it is going to be needing some kind of search and/or filtering functionalities. We were going to use WebSocket and SQL queries to achieve this before running out of time.

Improved outlook: the outlook of the frontend is quite rough at this point. A bit of css magic wouldn't hurt.

You can find a lot of unimplemented functionalities by going through our Figma, which you can find in "further development" page. There is also listed all the planned features that didn't get implemented.
