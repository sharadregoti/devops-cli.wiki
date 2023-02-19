Devops CLI's architecture is inspired from `terraform`. Where it has a core binary which loads the intended functionality via Plugins (Similar to providers of terraform). Every plugin interacts with an entity via various methods & passes the result to the main binary.

The communication between Core binary & Plugin is handled by GRPC contract.

The data from the core binary is consumed via REST API