# Amplify Fusion Wikimedia Event Stream Demo

[Wikimedia Event Stream](https://wikitech.wikimedia.org/wiki/Event_Platform/EventStreams_HTTP_Service#) is a web service that exposes continuous streams of structured event data. It does so over HTTP using chunked transfer encoding following the Server-Sent Events protocol (SSE).

In this demo we'll expose a REST API calls the SSE server using the Fusion SSE Client component.

## Test Server

You can call as follows:

```bash
curl -N https://stream.wikimedia.org/v2/stream/recentchange
```

```bash
curl -N \
  -H "Accept: text/event-stream" \
  -H "User-Agent: lbrenman99@hotmail.com" \
  https://stream.wikimedia.org/v2/stream/recentchange
```

## Sample OAS Doc

This is a sample front end API spec that exposes some of the streams: Recent changes, Page Creationa nd Page Deletion.

```yaml
openapi: 3.1.0
info:
  title: Wikimedia EventStreams API
  version: 1.0.0
  description: Server-Sent Events streams from Wikimedia.

servers:
  - url: https://stream.wikimedia.org

paths:
  /v2/stream/recentchange:
    get:
      summary: Recent changes
      parameters:
        - name: User-Agent
          in: header
          required: true
          description: Descriptive User-Agent required by Wikimedia.
          schema:
            type: string
            default: AmplifyIntegration/1.0 (support@axway.com)
            example: AmplifyIntegration/1.0 (support@axway.com)
        - name: Accept
          in: header
          required: true
          schema:
            type: string
            default: text/event-stream
            example: text/event-stream
      responses:
        "200":
          description: SSE stream of recent changes
          content:
            text/event-stream:
              schema: {}
              example: |
                event: message
                data: {"title":"Main Page","user":"ExampleUser","type":"edit"}

  /v2/stream/page-create:
    get:
      summary: Page creations
      parameters:
        - name: User-Agent
          in: header
          required: true
          description: Descriptive User-Agent required by Wikimedia.
          schema:
            type: string
            default: AmplifyIntegration/1.0 (support@axway.com)
            example: AmplifyIntegration/1.0 (support@axway.com)
        - name: Accept
          in: header
          required: true
          schema:
            type: string
            default: text/event-stream
            example: text/event-stream
      responses:
        "200":
          description: SSE stream of page creations
          content:
            text/event-stream:
              schema: {}
              example: |
                event: message
                data: {"title":"New Article","user":"ExampleUser","type":"create"}

  /v2/stream/page-delete:
    get:
      summary: Page deletions
      parameters:
        - name: User-Agent
          in: header
          required: true
          description: Descriptive User-Agent required by Wikimedia.
          schema:
            type: string
            default: AmplifyIntegration/1.0 (support@axway.com)
            example: AmplifyIntegration/1.0 (support@axway.com)
        - name: Accept
          in: header
          required: true
          schema:
            type: string
            default: text/event-stream
            example: text/event-stream
      responses:
        "200":
          description: SSE stream of page deletions
          content:
            text/event-stream:
              schema: {}
              example: |
                event: message
                data: {"title":"Deleted Article","user":"AdminUser","type":"delete"}
```

## Test Fusion API

A sample curl command for the activated API with API Key front end security.

```bash
curl --location 'https://axway-appc-se-design.sandbox.fusion.services.axway.com:4443/wikistream/v2/stream/recentchange' \
--header 'x-api-key: yGLo9P8gPpu8531lihdD-C57qFPqEuUF'
```