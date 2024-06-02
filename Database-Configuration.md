# Register Database Configuration

We currently support using [Annoy](https://github.com/spotify/annoy) to store data. Due to its limitations, we also use [SQLite](https://www.sqlite.org/index.html) to store external information such as content, ID, index, and other metadata for each chunk.

To merge neighboring chunks, we use the concept of a `document`. A document is a collection of chunks from the same source, such as a book, article, or other content. Each chunk has a **unique** `index` property to identify its order within the document. When a chunk is retrieved from our store, we attempt to include neighboring chunks if the passage with them is more relevant to the query.

## Quick Start

1. Modify the `docker/docker-compose.yml` file: 

You need to change the mount point for the `store` service. An example configuration is shown below:

``` yaml
store:
    container_name: wisdomentor2.0-store
    image: wisdomentor2.0-store:latest
    build: ./store
    ports:
      - "10001:10001"
    networks:
      - store-network
    volumes:
      - /home/roo/dream/RAG/data/AnnStore:/app/data
```

Replace `/home/roo/dream/RAG/data/AnnStore` with your actual mount point.

If you want to change the port to 12345 or another port, update the `ports` section as shown below:

```yaml
ports:
      - "12345:10001"
```

2. Modify `app_register_config.json` file

If you didn't change the port and are running the Docker container locally, you can use the default configuration. However, if you changed the port or are running the Docker container on a remote server, you need to update the args of the database component.

For example, if you change the port to 12345 and start the container on 1.1.1.1, the configuration should look like this:

```json
"database": [
            {
                "name": "ann",
                "args": {
                    "router_path": "http://1.1.1.1",
                    "port": "12345"
                }
            }
        ]
```

By following these steps, you will configure the database for RegisterRAG to suit your specific deployment environment.