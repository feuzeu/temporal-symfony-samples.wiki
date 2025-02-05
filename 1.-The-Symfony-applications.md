There are 3 applications in the `apps` subdir.
- An API to interact (start, query, signal) with the workflows: `apps\workflow-api`.
- A first worker to execute Temporal workflow functions: `apps\workflow-worker`.
- A second worker to execute Temporal activity functions: `apps\activity-worker`.

The workers are powered by the [RoadRunner](https://roadrunner.dev/) application server.
The workflow workers and activity workers are configured to listen on two separate queues on the Temporal server.

The API run either with [Nginx Unit](https://unit.nginx.org/), [FrankenPHP](https://frankenphp.dev/), `Nginx+PHP-FPM` or [RoadRunner](https://roadrunner.dev/).

The workflow examples are taken from the [Temporal PHP SDK sampes](https://github.com/temporalio/samples-php), and modified to adapt to the Symfony applications.

### The all-in-one application

The Docker Compose file in the `docker/all-in-one` directory will start a single container running the `apps/all-in-one` Symfony app with the [RoadRunner](https://roadrunner.dev/) application server.

This app implements the API and a single worker to process both Temporal worlflows and activities, and the RoadRunner server is configured to process both incoming HTTP and Temporal requests.

### Running the samples

The `docker/server/docker-compose.yml` file will start the Temporal server.

It is the same as in the [Temporal PHP SDK samples](https://github.com/temporalio/samples-php), but without the PHP application container.
It needs to be started before running the Symfony applications.

The `docker/apps/docker-compose.yml` file will start the 3 Symfony applications, which need to connect to the Temporal server, using the address or hostname set in the `environment` section in the docker-compose file.

Before starting the applications, first build the containers, then install the PHP packages with `Composer`.

If you want to use the `all-in-one` application,

```bash
cd docker/all-in-one/

docker-compose build
docker-compose run --rm --user temporal worker composer install

docker-compose up -d
```

For the three other apps,

```bash
cd docker/apps/

docker-compose build
docker-compose run --rm --user temporal activity-worker composer install
docker-compose run --rm --user temporal workflow-worker composer install
docker-compose run --rm --user temporal workflow-api-nginx-unit composer install

docker-compose up -d
```

By default, the `workflow-api` app will be started in the `Nginx Unit` container.
The other application servers (`FrankenPHP` and `PHP-FPM`) can be enabled by uncommenting their definition in the `docker-compose.yml` file.

Each application server is configured to be available on a separate port:
- Nginx Unit: http://localhost:9300
- FrankenPHP: http://localhost:9301
- Nginx+PHP-FPM: http://localhost:9302
- RoadRunner: http://localhost:9303

### Swagger

The `workflow-api` app also provides a [Swagger](https://swagger.io/) webpage, which is configured in the `apps/workflow-api/config/packages/nelmio_api_doc.yaml` file.

The page is available at `/api/doc` in each of the 4 `workflow-api` containers.

