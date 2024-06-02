# RegisterRAG Embedding Configuration

The Embedding component is designed to process sentences or paragraphs. Due to the length limitations of the embedding model, if the context exceeds 512 tokens, it is essential to use a splitter to divide the text prior to utilizing the embedding service.

We currently support the [Bge-m3](https://huggingface.co/BAAI/bge-m3) and [Bert](https://huggingface.co/google-bert/bert-base-chinese) embedding models. Bge-m3 has a dimensionality of 1024, while Bert features a dimensionality of 768. Given the differences in dimensions, you should select one model and consistently use the same model **without switching**.

Before launching the embedding service, **ensure** that Nvidia drivers are installed on your system. Currently, AMD or Intel GPUs are not supported.

## Quick Start

1. Modify `docker-compose.yml` file:

To change the port to 12345 and utilize GPU0, update the `embedding` section as follows:

```yaml
embedding:
    container_name: wisdomentor2.0-embedding
    image: wisdomentor2.0-embedding:latest
    build: ./embedding
    ports:
      - "12345:10000"
    networks:
      - embedding-network
    deploy:
      resources:
        reservations:
          devices:
            - capabilities: [ gpu ]
    environment:
      - NVIDIA_VISIBLE_DEVICES=0
```

2. Modify `app_register_config.json` file:

If you have set the port to 12345 and are operating the docker container on "1.1.1.1," and have chosen Bge-m3 for its higher precision, configure it as shown below:

```json
"embedding": {
            "name": "bge",
            "args": {
                "router_path": "http://1.1.1.1",
                "port": "12345"
            }
        },
```

If you prefer to use Bert for cost considerations, change the `name` from `bge` to `bert`. An example configuration is as follows:

```json
"embedding": {
            "name": "bert",
            "args": {
                "router_path": "http://localhost",
                "port": "10000"
            }
        },
```