##Shoal Provenience

Shoal is developed by the University of Victoria High Energy Physics Research Computing Group and their collaborators.

##Components and Licensing

Shoal component's are all licensed as described in the [Shoal README](https://github.com/hep-gc/shoal/blob/master/README.md).

Shoal Depends on:

 - Python 2.4 plus for client, and 2.6+ for the agent and server.
 - An AMQP message broker, currently RabbitMQ, however any AMQP adherent system will work.

## Release and Deployment Criteria

Shoal's source code is released on GitHub at: https://github.com/hep-gc/shoal

Release of the production versions of Shoal are done at the discretion University of Victoria High Energy Physics Research Computing Group in consultation with the user Shoal community. The Shoal Server remains backwards compatible with agent and client where ever possible. We have not yet seen a case where we have been required to break this backwards compatibility.