Information about project's central server
# Overview
Central server is a Node.js application which is responsible for control of connected local deploy nodes via user's front-end.
# Specifications
## Git
Central server can use webhooks to trigger deploys.Different webhook url is generated for each deploy.
## Database
Central server stores information about users, deploys and deploy servers with MongoDB.
## RPC
Central server uses metarhia-jstp RPC to communicate with local deploy nodes.Connection is established by deploy nodes,with login\password authorization.It can call procedures and emit events, and also retrieve events from deploy nodes for real-time stats.
### Reconnection
If deploy event happened after connection loss, it will be emited again on reconnection.
## REST API (?)
Placeholder