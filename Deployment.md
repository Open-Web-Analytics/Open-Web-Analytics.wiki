The OWA framework can be deployed in a number of configurations that allow for the separation of event recording, event queuing, and event processing functions. These different configuration options enable OWA to be run in either a distributed or centralized manner to meet different scalability and management requirements.

## Deployment Scenarios

### Centralized Event Recording, Queuing, and Processing

This is OWA's simplest deployment mode, as only a single instance of OWA is deployed on a single server.

_(Diagram to be added.)_

### Distributed Event Recording, Centralized Queuing and Processing

This scenario allows for a fan-out of event recording across multiple servers.

_(Diagram to be added.)_

### Distributed Event Recording and Queuing, Centralized Processing

This scenario provides for maximum scalability of event recording and queuing across multiple servers.

_(Diagram to be added.)_

## Related Documentation

See OWA's different [[Event Queueing]] modes for more information.

## Hosting Companies with "one-click" OWA deploys

- Dreamhost
- Render ([deploy docs](https://render.com/docs/deploy-open-web-analytics))
