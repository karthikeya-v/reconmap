[![Gitter](https://badges.gitter.im/reconmap/community.svg)](https://gitter.im/reconmap/community)
[![Twitter](https://img.shields.io/twitter/follow/reconmap?style=social&logo=twitter&style=flat)](https://twitter.com/reconmap)
[![YouTube](https://img.shields.io/static/v1?label=YouTube&message=Subscribe&color=red&style=flat&logo=youtube)](https://www.youtube.com/reconmap)

# Reconmap

Reconmap is a vulnerability assessment and penetration testing platform that helps pentesters and other infosec teams collaborate on security projects, from planning, to testing and reporting. The tool's aim is to go from recon to report in the least possible time.

## Demo

Details on how to connect to the live demo server can be found [here](https://docs.reconmap.com/live-demo.html).

## Documentation

Go to [https://docs.reconmap.com](https://docs.reconmap.com) to find the user, admin and developer manuals.

## Runtime requirements

- Docker
- [Docker compose](https://docs.docker.com/compose/install/) 2+

## How to run it locally with Docker compose 

1. First you need to start your docker containers:

```sh
docker-compose up -d
```

2. After this, open your browser at http://localhost:5500

## Integration with other web applications

Reconmap is designed to be flexible and can be integrated with other web applications. This can be achieved through API integration, authentication integration, and UI integration.

### Integrated deployment using Docker Compose

This repository provides an example of an integrated deployment using `docker-compose`. This setup uses a reverse proxy to serve the Reconmap web client under a sub-path (`/reconmap`) and to proxy requests to the API and authentication services.

To run the integrated deployment:

1.  Start the docker containers using the `docker-compose.integrated.yml` file:
    ```sh
    docker-compose -f docker-compose.integrated.yml up -d
    ```
2.  Open your browser at `http://localhost/reconmap`.

This setup is defined in the following files:
*   `docker-compose.integrated.yml`: The Docker Compose file for the integrated deployment.
*   `nginx.conf`: The Nginx configuration for the reverse proxy.
*   `environment.integrated.js`: The frontend configuration for the integrated deployment.

### Integration points

Here are the main integration points that you can use to customize your Reconmap deployment:

#### API Integration

The Reconmap backend exposes a REST API that can be used to interact with the application programmatically. You can use this API to automate tasks, create custom reports, or to integrate Reconmap with other tools.

The API is served by the `api` service. In the integrated deployment example, it is available under the `/api` path.

You can find the API documentation in the [developer manual](https://docs.reconmap.com/developer-manual/rest-api.html).

#### Authentication Integration

Reconmap uses [Keycloak](https://www.keycloak.org/) for identity and access management. Keycloak is a standard-based (OAuth 2.0, OpenID Connect) identity provider, which makes it easy to integrate with other applications.

You can configure Reconmap to:
*   Use an existing Keycloak instance.
*   Delegate authentication to other identity providers (e.g., LDAP, Active Directory, or social providers).

The Keycloak configuration is located in `config.json` for the backend and `environment.js` for the frontend.

#### UI Integration

The Reconmap frontend is a single-page application that can be configured to fit into your existing web environment.

##### Context Path

You can serve the Reconmap web client from a sub-path of your domain (e.g., `www.your-company.com/reconmap`). This is configured using the `VITE_CONTEXT_PATH` variable in the `environment.js` file.

The `docker-compose.integrated.yml` example demonstrates how to do this using a reverse proxy.

##### CORS

To allow other web applications to make requests to the Reconmap API, you need to configure the Cross-Origin Resource Sharing (CORS) settings. This is done in the `cors.allowedOrigins` section of the `config.json` file. You need to add the domains of your other web applications to this list.

##### White-labeling

You can customize the look and feel of Reconmap by changing the logo. The `VITE_LOGO_URL` variable in the `environment.js` file allows you to specify a custom logo.

## How to contribute

Here are some things you could do to become a contributor:

- **★ Star this project on Github ★**
- Read the [documentation](https://docs.reconmap.com) and improve it by opening a pull request against [this repo](https://github.com/reconmap/documentation).
- Suggest new features or ideas to the [discussion board](https://github.com/reconmap/reconmap/discussions)
- Improve the code of the [backend](https://github.com/reconmap/rest-api), [frontend](https://github.com/reconmap/web-client) or [cli](https://github.com/reconmap/command-line-tools) components
- Report security issues

Before you jump to make any changes make sure you have read the [contributing guidelines](CONTRIBUTING.md). This would save us all time. Thanks!

## How to report bugs

If you have bugs to report please use the [issues](https://github.com/reconmap/reconmap/issues) tab on Github to submit the details.

If you want to chat to somebody on the development team head to our [Gitter](https://gitter.im/reconmap/community) channel.
