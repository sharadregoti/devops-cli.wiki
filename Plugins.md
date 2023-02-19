# Basic Info

## What is a plugin
A plugin is a separate process, which get loaded by the core binary. The plugin interacts with some entity & sends the result back to the core binary. 

## Where is a plugin installed on my machine?
All plugins are installed at `$HOME/.devops/plugins/<plugin-name>`

## Plugin Configuration
Plugins are written independent of the core binary. There internal working varies upon the implementation & they just have to satisfy the GRPC contract to make it work with core binary. So a plugin may or may not have a configuration option.

## Terminologies & Mapping of terminology with UI
Devops CLI has created some terminolgies to make it easier to work with plugins & UI. Below is the list of them.

* **Resource Types**
These are the resource a system exposes or uses. 

    For example: 
    * Kubernetes has (Pods, Configmaps, Deployments etc...)
    * Helm has (Charts, Releases, Repositories etc...)
    * Gitlab has (Pipelines etc...)

* **Resource**
These are instances of a resource.
* Isolators (Grouping of resource types)
Every resource type is isolated using some kind of constraint. Regardless, a plugin may or may not have isolators.

    For example: 
    * Kubernetes has `Namespaces`
    * Helm has `Namespaces`
    * AWS has `regions`

* Normal Actions (CRUD)
These are the basic CRUD operations that can be performed on a resources. End user does not have any control on this operation. It upto the implementator of plugin on what operation he supports.

* Specific Actions 
Every resource an have a specific action. A specific action is some kind of operation that can be only performed on that resource

    For example: 
    * Kubernetes has (describe on pods, shell on pods etc...)
    * Helm has (viewing values of a release, viewing resources installed by a release)

End user can customize according to their need. We see this in more detail next.

## Mapping With UI
![devops-cli](https://user-images.githubusercontent.com/24411676/219943016-cbcaacd7-443f-4e33-84e9-41854b818995.png)


## Specific actions In detail


# Available Plugins

## Kubernetes
Interacts with Kubernetes API

### Configuration
Example k8s plugin configuration, You can find/create the configuration file at `$HOME/.devops/plugins/kubernetes/config.yaml`

```
kube_configs:
    # Human readable name to identify the kubeconfig file in UI.
  - name: aws-dev-cluster
    # The path to the kubeconfig file, It should be an absolute path
    path: "/home/sharad/dev2.kubeconfig"
    contexts: 
        # All the contexts in the given kube-config file will be automatically loaded.
        # But if you want to change certain supported settings for a context, such as the below one. You can specify the context name & specific fields to override the settings
      - name: "default"
        # The following namespace will be shown by default, when devops-cli connects to this cluster
        default_namespaces_to_show: 
          - "default"
          - "dev"
```

### How does K8s plugin, manage authentication with K8s clusters & manage context?
1. By default, when the plugin starts. It loads the default kube-config file found at `$HOME/.kube/config` & all the contexts in it.
2. This plugin does not use environment variables or command line flags to load authentication credentials.
3. Authentication is managed via files & files only, to connect to a K8s cluster. You need to specify path to the valid kube config file.
4. To use kube-config files other than the default location. You can update `config.yaml` of the plugin & specify the path to the kube-config file. See the above example config.

# Writing your own plugin