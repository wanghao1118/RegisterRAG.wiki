# Installation Guide

Follow the steps below to install RegisterRAG on your system:

## Step 1: Clone the Repository

First, clone the repository from GitHub:

``` bash
git clone https://github.com/Charon-ops/RegisterRAG.git
```

Navigate to the project directory:

```bash
cd RegisterRAG
```

## Step 2: Modify Configuration Files

### GPU Configuration

Ensure you have installed Nvidia drivers on your system. If not already installed, please do so before proceeding.

Before launching the service, tailor the `docker-compose.yml` file to align with your GPU configuration. Our server utilizes four graphics cards; however, all services except the `zip` service are designated to the third card. Adjust the `NVIDIA_VISIBLE_DEVICES` setting to match your specific GPU setup.

**Note**: RegisterRAG has been tested exclusively on NVIDIA GPUs running Ubuntu 20.04. If you encounter issues with AMD GPUs, MacOS, or Windows, please report these via an issue submission. We actively encourage contributions to solve these problems. Your input is invaluable to us.

### Data Mount Point

Adjust the mount point for the store service by modifying the `volumes` section in the `docker-compose.yml` under the `store` service:

Example modification:

``` yaml
services:
  store:
    volumes:
      - /home/ubuntu/data/AnnStore:/app/data
```

### HF_ENDPOINT Configuration

The setup process requires downloading large model weights. To optimize download times based on your network conditions, adjust the `HF_ENDPOINT` setting in the Dockerfile. By default, it uses the [hf-mirror](https://hf-mirror.com/) repository.

Example modification in Dockerfile:

``` dockerfile
# path: RegisterRAG/docker/embedding/Dockerfile
HF_ENDPOINT=https://hf-mirror.com  huggingface-cli download --resume-download BAAI/bge-m3 --local-dir weights/bge-m3
```

## Step 3: Start the Service

With the modifications complete, you're ready to launch the service. Navigate to the docker directory:

```bash
cd docker
docker-compose up
cd ..
```

Wait for the container to start successfully. Once started, RegisterRAG will be deployed successfully.

For detached mode, avoiding terminal attachment to the containers:

``` bash
cd docker
docker-compose up -d
cd ..
```

To launch specific services:

``` bash
docker-compose up embedding -d
```

Replace `embedding` with the name of the service you wish to start.

## Step4: Stopping the Service

To stop the service, execute the following commands:

``` bash
cd docker
docker-compose down
```

This command stops all running containers associated with the service.

These instructions are designed to help you install and configure RegisterRAG on your system smoothly. If you encounter any issues or need further assistance, please refer to our [FAQ and Troubleshooting section]() or [contact our support team]() directly. Alternatively, you can report issues by submitting a ticket.
