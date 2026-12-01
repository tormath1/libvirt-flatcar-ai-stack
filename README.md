# CNCF local AI stack

This repository is for demo purposes: DO NOT USE THIS IN PRODUCTION.

The idea is to show how to run an AI stack with CNCF components only behind the same endpoint. Here's an example with Pi:
![pi](./pics/pi.png)

Using the following configuration:
```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "kaito-gemma": {
      "baseUrl": "http://192.168.122.200/v1",
      "api": "openai-completions",
      "apiKey": "unused",
      "headers": { "X-Gateway-Model-Name": "gemma-2-2b-instruct" },
      "compat": { "supportsDeveloperRole": false },
      "models": [{ "id": "gemma-2-2b-instruct", "contextWindow": 8192 }]
    },
    "kaito-llama": {
      "baseUrl": "http://192.168.122.200/v1",
      "api": "openai-completions",
      "apiKey": "unused",
      "headers": { "X-Gateway-Model-Name": "llama-3.2-1b-instruct" },
      "compat": { "supportsDeveloperRole": false },
      "models": [{ "id": "llama-3.2-1b-instruct", "contextWindow": 8192 }]
    }
  }
}
```

## How to use it

Requirements:
* Libvirt host (local or remote)
* OpenTofu, Helm and Kubectl are in the "${PATH}"
* At least one public SSH key (`ssh_keys`) in `./terraform.tfvars`

### Setup the Kubernetes cluster

```bash
make lb
```

With this command, you will:
* deploy a simple Kubernetes cluster with 3 nodes powered by Flatcar (with auto-update enabled for kubernetes patch releases)
* setup CNI + Gateway API + Gateway API Inference extension with Cilium
* setup Metal LB

### Setup the AI stack

Once the cluster is up-and-running you can deploy the AI stack:
```
make models
```

With this command, you will:
* deploy Kaito for the inference
* deploy AI Runway as an AI Manager
* deploy two small models with Gateway API Inference Extension enabled

![deployment](./pics/deployment.png)

### Usage

Find the Gateway API endpoint:
```
$ kubectl get gateway
```

or use the dashboard directly:
```
$ make ai-manager-dashboard
```

![access](./pics/access.png)
