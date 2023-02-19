## What is a plugin
A plugin is a separate process, which get loaded by the core binary. The plugin interacts with some entity & sends the result back to the core binary. 

## Plugin Configuration
Plugins are written independent of the core binary. There internal working varies upon the implementation & they just have to satisfy the GRPC contract to make it work with core binary. So a plugin may or may not have a configuration option.

# Available Plugins

## Kubernetes

### Configuration
```
kube_configs:
  - name: aws-dev-cluster
    path: "/home/sharad/dev2.kubeconfig"
    contexts: 
      - name: "default"
        default_namespaces_to_show: 
          - "default"
          - "dev"
```