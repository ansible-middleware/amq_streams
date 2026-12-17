# AMQ Streams KRaft Role

This role orchestrates the initialization and configuration of Apache Kafka in KRaft (Kafka Raft Metadata) mode, removing the traditional dependency on ZooKeeper. It handles the mandatory bootstrapping process by generating a unique Cluster UUID (if not provided) and executing kafka-storage.sh to format the storage directories with the necessary metadata. Additionally, it prepares the critical configuration parameters required for a ZooKeeper-less environment, ensuring the correct setup of process roles, controller quorums, and the strict separation of broker and controller listeners.

## Requirements

* **Role Dependencies**: `amq_streams_common` (must be run first to install the Kafka binaries).
* **Kafka Version**: Designed for Kafka 4.0.0+ or Kafka 3.x with KRaft enabled.

## Role Variables

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `amq_streams_install_dir` | `/opt` | The base directory where AMQ Streams/Kafka is installed. |
| `amq_streams_kafka_home` | `{{ amq_streams_install_dir }}/kafka_{{ amq_streams_common_version }}/` | The absolute path to the Kafka installation home directory. |
| `amq_streams_kraft_config_dir` | `{{ amq_streams_kafka_home }}/config` | The directory containing `server.properties` and other config files. |
| `amq_streams_kraft_data_dir` | `/var/lib/{{ amq_streams_kraft_service_name }}` | The directory where Kafka stores its KRaft metadata and log data. |
| `amq_streams_cluster_id` | `""` | The UUID of the Kafka cluster. If left empty, the role will auto-generate a random UUID during the first run. |
| `amq_streams_kraft_node_id` | `1` | The unique integer ID for this specific broker/controller node. **Must be unique per host.** |
| `amq_streams_kraft_process_roles` | `"broker,controller"` | Defines the role of this node. Options: `broker`, `controller`, or `broker,controller` (combined). |
| `amq_streams_kraft_controller_quorum_voters` | `1@{{ ansible_host }}:{{ amq_streams_kraft_controller_port }}` | The voter connection string in the format `nodeId@host:port`. Must list all controller nodes in the cluster. |
| `amq_streams_kraft_listener_port` | `9092` | The port used for standard Client (broker) traffic. |
| `amq_streams_kraft_controller_port` | `9093` | The port used for Controller-to-Controller Raft communication. |
| `amq_streams_kraft_listeners` | *(See defaults)* | A list of all listeners to bind. Must include **both** the Controller and Broker listeners (e.g., `PLAINTEXT://...` and `CONTROLLER://...`). |
| `amq_streams_kraft_advertised_listeners` | *(See defaults)* | A list of listeners advertised to clients. Must **NOT** include controller listeners (Kafka rejects it when `process.roles` contains `broker`). |
| `amq_streams_kraft_controller_listener_names` | `"CONTROLLER"` | The listener name used by the controller quorum (must match an entry in `listeners`). |
| `amq_streams_kraft_inter_broker_listener_name` | `"PLAINTEXT"` | The listener name used for replication between brokers. |
| `amq_streams_kraft_security_protocol_map` | *(See defaults)* | A list of `NAME:PROTOCOL` entries used to build `listener.security.protocol.map`. Every listener name referenced in `amq_streams_kraft_listeners` / `amq_streams_kraft_inter_broker_listener_name` (e.g. `SASL_SSL`, `SSL`, `SASL_PLAINTEXT`) must have a matching entry here, otherwise `kafka-storage.sh format` fails with `No security protocol defined for listener <NAME>`. |
| `amq_streams_kraft_log_dirs` | `{{ amq_streams_kraft_data_dir }}` | The comma-separated list of directories for log data. Usually matches the data dir. |
| `amq_streams_kraft_log_retention_hours` | `168` | The number of hours to keep log segments before deletion (Default: 7 days). |
| `amq_streams_kraft_priv_escalation` | `yes` | Controls whether tasks (like creating directories and formatting storage) run with elevated privileges (`become: true`). |
| `amq_streams_kraft_service_name` | `amq_streams_kraft` | The systemd service name for the KRaft node. |
| `amq_streams_kraft_properties_template` | `templates/server.properties.j2` | The Jinja2 template used to render the server configuration. |
| `amq_streams_kraft_service_config_template` | `templates/service.conf.j2` | The Jinja2 template used for the systemd environment file. |
| `amq_streams_kraft_service_config_file` | `/etc/kraft.conf` | The path to the systemd environment file on disk. |
| `amq_streams_kraft_logs_dir` | `/var/log/amq_streams_kraft/` | The directory for service log output. |
| `amq_streams_kraft_java_heap_opts` | `-Xmx1G -Xms1G` | Default values to apply to `KAFKA_HEAP_OPTS` env variable. |
| `amq_streams_kraft_listener_port_skip_wait` | `false` | Whether to skip waiting for the listener port to become available. |
| `amq_streams_kraft_server_log_validation_min_size` | `20` | Minimum size of the server log to consider the node running and functional. |
| `amq_streams_kraft_auth_enabled` | `false` | Enable SASL authentication for KRaft listeners. |
| `amq_streams_kraft_auth_scram_enabled` | `false` | Enable the SASL SCRAM login module in the JAAS config. |
| `amq_streams_kraft_auth_config` | `/etc/kraft-jaas.conf` | Path to the JAAS config file on the target host. |
| `amq_streams_kraft_auth_config_template` | `templates/kraft-jaas.conf.j2` | Template used to render the JAAS config. |
| `amq_streams_kraft_auth_sasl_mechanisms` | `PLAIN` | List of SASL mechanisms written to `sasl.enabled.mechanisms`. |
| `amq_streams_kraft_auth_plain_users` | *(unset)* | List of `{username, password}` entries for the JAAS `PlainLoginModule`. |
| `amq_streams_kraft_auth_scram_users` | *(unset)* | List of `{username, password}` entries added at format time via `kafka-storage.sh --add-scram`. |
| `amq_streams_kraft_inter_broker_auth_sasl_mechanisms` | *(unset)* | Value for `sasl.mechanism.inter.broker.protocol` (must be in `amq_streams_kraft_auth_sasl_mechanisms`). |
| `amq_streams_kraft_inter_broker_auth_broker_username` | *(unset)* | Inter-broker SASL username written into the JAAS config. |
| `amq_streams_kraft_inter_broker_auth_broker_password` | *(unset)* | Inter-broker SASL password written into the JAAS config. |
| `amq_streams_kraft_controller_auth_sasl_mechanisms` | *(unset)* | Value for `sasl.mechanism.controller.protocol`. When set, JAAS also includes a `controller.KafkaServer` context (uses inter-broker credentials). Map `CONTROLLER` to `SASL_PLAINTEXT` or `SASL_SSL`. |
| `amq_streams_kraft_tls_enabled` | `false` | Enable TLS keystore/truststore settings in `server.properties`. |
| `amq_streams_kraft_tls_client_auth` | `none` | Value for `ssl.client.auth` (`none`, `requested`, or `required`). Use `none` for typical SASL_SSL (TLS encrypts, SASL authenticates). |
| `amq_streams_kraft_listener_tls_port` | `9094` | Port opened in firewalld when TLS is enabled (listener list is still set via `amq_streams_kraft_listeners`). |
| `amq_streams_kraft_tls_keystore_dir` | `/tmp` | Local directory that contains the server keystore to copy. |
| `amq_streams_kraft_tls_keystore` | `server.keystore.jks` | Keystore filename. |
| `amq_streams_kraft_tls_keystore_location` | `/opt` | Destination directory for the server keystore. |
| `amq_streams_kraft_tls_keystore_password` | *(placeholder)* | Keystore password. |
| `amq_streams_kraft_tls_truststore_dir` | `/tmp` | Local directory that contains the server truststore to copy. |
| `amq_streams_kraft_tls_truststore` | `server.truststore.jks` | Truststore filename. |
| `amq_streams_kraft_tls_truststore_location` | `/opt` | Destination directory for the server truststore. |
| `amq_streams_kraft_tls_truststore_password` | *(placeholder)* | Truststore password. |

## TLS Encryption

Set `amq_streams_kraft_tls_enabled: true` and provide a keystore/truststore. Update `amq_streams_kraft_listeners`, `amq_streams_kraft_advertised_listeners`, `amq_streams_kraft_inter_broker_listener_name`, and `amq_streams_kraft_security_protocol_map` so every listener name maps to `SSL` or `SASL_SSL` as required.

Point `amq_streams_kraft_listener_port` at the TLS port so the role wait and firewall tasks match the listener that is actually open. Keep the CONTROLLER listener on `{{ ansible_host }}` (not `0.0.0.0`).

```yaml
  vars:
    amq_streams_kraft_tls_enabled: true
    amq_streams_kraft_tls_keystore_dir: ./certs
    amq_streams_kraft_tls_truststore_dir: ./certs
    amq_streams_kraft_tls_keystore_password: password
    amq_streams_kraft_tls_truststore_password: password
    amq_streams_kraft_listener_port: "{{ amq_streams_kraft_listener_tls_port }}"
    amq_streams_kraft_listeners:
      - "SSL://0.0.0.0:{{ amq_streams_kraft_listener_tls_port }}"
      - "CONTROLLER://{{ ansible_host }}:{{ amq_streams_kraft_controller_port }}"
    amq_streams_kraft_advertised_listeners:
      - "SSL://{{ ansible_host }}:{{ amq_streams_kraft_listener_tls_port }}"
    amq_streams_kraft_inter_broker_listener_name: "SSL"
```

## SASL SCRAM Authentication

Set `amq_streams_kraft_auth_enabled: true` and, for SCRAM, `amq_streams_kraft_auth_scram_enabled: true`. Include `SCRAM-SHA-512` (or `SCRAM-SHA-256`) in `amq_streams_kraft_auth_sasl_mechanisms` and set `amq_streams_kraft_inter_broker_auth_sasl_mechanisms` to the same mechanism. Provide `amq_streams_kraft_auth_scram_users` so the first SCRAM users are created at `kafka-storage.sh format` time (`--add-scram` uses every `SCRAM-*` entry from `amq_streams_kraft_auth_sasl_mechanisms`). Provide inter-broker credentials for multi-broker JAAS. Listener names must use `SASL_PLAINTEXT` or `SASL_SSL` in `amq_streams_kraft_listeners` / `amq_streams_kraft_security_protocol_map`.

To authenticate the controller listener as well, set `amq_streams_kraft_controller_auth_sasl_mechanisms`, map `CONTROLLER` to `SASL_PLAINTEXT` or `SASL_SSL`, and reuse the inter-broker username/password in the generated `controller.KafkaServer` JAAS block.

```yaml
  vars:
    amq_streams_kraft_auth_enabled: true
    amq_streams_kraft_auth_scram_enabled: true
    amq_streams_kraft_auth_sasl_mechanisms:
      - SCRAM-SHA-512
    amq_streams_kraft_inter_broker_auth_sasl_mechanisms: SCRAM-SHA-512
    amq_streams_kraft_controller_auth_sasl_mechanisms: SCRAM-SHA-512
    amq_streams_kraft_inter_broker_auth_broker_username: interbroker
    amq_streams_kraft_inter_broker_auth_broker_password: secret
    amq_streams_kraft_auth_scram_users:
      - username: admin
        password: secret
      - username: interbroker
        password: secret
    amq_streams_kraft_listener_port: "{{ amq_streams_kraft_listener_tls_port }}"
    amq_streams_kraft_listeners:
      - "SASL_SSL://0.0.0.0:{{ amq_streams_kraft_listener_tls_port }}"
      - "CONTROLLER://{{ ansible_host }}:{{ amq_streams_kraft_controller_port }}"
    amq_streams_kraft_advertised_listeners:
      - "SASL_SSL://{{ ansible_host }}:{{ amq_streams_kraft_listener_tls_port }}"
    amq_streams_kraft_inter_broker_listener_name: "SASL_SSL"
    amq_streams_kraft_security_protocol_map:
      - "CONTROLLER:SASL_PLAINTEXT"
      - "SASL_SSL:SASL_SSL"
    amq_streams_kraft_tls_enabled: true
    amq_streams_kraft_tls_client_auth: none
```

Additional SCRAM users after startup can still be managed with the Kafka admin tooling (same operational step as with `amq_streams_broker` `user-scram` tasks).

## Example Playbook

This role is self-contained and does **not** require `amq_streams_broker`. It configures KRaft, formats storage, and starts the Kafka service. For ZooKeeper-based deployments, use `amq_streams_broker` instead.

```yaml
---
- hosts: kafka_nodes
  roles:
    # Install Java and Kafka Binaries
    - role: amq_streams_common

    # Configure, format storage, and start Kafka
    - role: amq_streams_kraft
```

## Rolling Upgrade

The role supports rolling upgrades of KRaft clusters with no downtime. The upgrade
task stops the node, installs the new version, redeploys the configuration, restarts
the service, and validates it is healthy before moving to the next node.

The playbook **must** use `serial: 1` to upgrade one node at a time.

> **Note:** The default `amq_streams_kraft_data_dir` changed from `{{ amq_streams_kafka_home }}/data/kraft`
> (version-specific) to `/var/lib/{{ amq_streams_kraft_service_name }}` (version-independent). The old
> default silently shifted path on every Kafka upgrade because `amq_streams_kafka_home` includes the
> Kafka version (e.g., `/opt/kafka_2.13-3.8.0` → `/opt/kafka_2.13-3.9.0`). Existing data in the old
> location is migrated automatically on the first run (regular or upgrade). If you run the regular
> playbook first, use `serial: 1`, as the migration stops Kafka on each node while moving the data.

```yaml
---
- hosts: kafka_nodes
  serial: 1
  vars:
    amq_streams_common_product_version: "4.1.0"
  tasks:
    - name: "Rolling upgrade of KRaft node"
      ansible.builtin.include_role:
        name: amq_streams_kraft
        tasks_from: upgrade.yml
```

## License

Apache License v2.0 or later

## Author Information

* [Ranabir Chakraborty](https://github.com/RanabirChakraborty)
