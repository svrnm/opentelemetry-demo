# Email Service

The Email service "sends" an email to the customer with their order details by
rendering it as a log message. It expects a JSON payload like:

```json
{
  "email": "some.address@website.com",
  "order": "<serialized order protobuf>"
}
```

## Configuration

| Variable           | Default     | Description                                                           |
|--------------------|-------------|-----------------------------------------------------------------------|
| `FLAGD_HOST`       | `localhost` | Hostname of the flagd service.                                        |
| `FLAGD_PORT`       | `8013`      | Port for the flagd gRPC API.                                          |
| `FLAGD_PROTOCOL`   | `grpc`      | Feature flag provider protocol. Supported values: `grpc` and `ofrep`. |
| `FLAGD_OFREP_PORT` | `8016`      | Port for the flagd OFREP API.                                         |
| `OFREP_ENDPOINT` | _(unset)_ | Full OFREP base URL (for example `https://flagd.example.com/`). When set, it is used instead of `http://FLAGD_HOST:FLAGD_OFREP_PORT`. |

## Local Build

We use `bundler` to manage dependencies. To get started, simply `bundle install`.

## Running locally

You may run this service locally with `bundle exec ruby email_server.rb`.

## Docker Build

From `src/email`, run `docker build .`
