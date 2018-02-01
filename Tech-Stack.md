This page details the technology choices that make up the backbone of the server stack.

![image of choices made for which technology stack to use for RideFlow](https://github.com/stephenhoward/rideflow/blob/master/docs/tech_stack.png?raw=true)

## Network/HTTP Layer

The api is served via hypnotoad over http. It sits behind an nginx proxy which communicates with the outside world over an SSL connection.

## Controller

The web service runs on Mojolicious with the Mojolicious::Plugin::OpenAPI to publish and validate the API spec.

## Model

The business logic lives in a model layer that sits above the storage layer. The model layer is backed by DBIx::Class for database access, and a yet-to-be determined caching layer to skip database access when feasible. The database is PostgreSQL.