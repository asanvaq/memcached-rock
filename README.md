# Memcached Rock

<a id="description-product"></a>

Memcached is a high-performance, distributed memory object caching system.

<a id="description-rock"></a>

 This image is a chiseled Ubuntu rock. It contains a minimal Memcached
  installation and the necessary tools to run and manage Memcached instances.
### prod-description

Memcached is a high-performance, distributed in-memory key-value cache. It stores frequently accessed data in RAM to reduce application latency and backend load. Cached data is ephemeral and may be evicted or lost; Memcached is not a persistent database.

### rock-description

This rock packages Memcached 1.6 for Ubuntu 26.04 in a minimal, chiseled Ubuntu image. It includes the Memcached binary and runtime packages for the Ubuntu base, SASL modules, and timezone data. The enabled Pebble service starts Memcached as the `_daemon_` user with `memcached -u _daemon_`. The rock uses Ubuntu's packaged Memcached without product patches; its changes are container-focused packaging and service configuration. Expose port 11211 and pass any desired Memcached arguments at launch. This image provides no durable storage, so cached data does not survive restarts.

<a id="run"></a>

# Get started

Run the Memcached rock and verify the server with a basic read/write request.

Use a container runtime such as Docker to start the Memcached rock:

```bash
docker run --name memcached-container \
    -p 11211:11211 \
    ubuntu/memcached:1.6-25.04_beta
```

The command publishes Memcached on `localhost:11211`.

Get instance statistics:

```bash
printf "stats\r\n" | nc -q 1 -w 1 127.0.0.1 11211
```

Write a value and read it back:

```bash
printf "set my_key 0 60 11\r\nhello world\r\n" | nc -q 1 -w 1 127.0.0.1 11211
printf "get my_key\r\n" | nc -q 1 -w 1 127.0.0.1 11211 | grep "hello world"
```

For available Docker options, see the [configuration reference](../reference/configuration.md).

<a id="inspect"></a>

# Inspect the Pebble plan

To view the Pebble services and checks defined in this rock, run:

```bash
docker run --rm ubuntu/memcached:1.6-25.04_beta plan
```

<a id="get-logs"></a>

# Get Pebble logs

To view the logs of the running container, run:

```bash
docker exec memcached-container pebble logs
```

To view logs for a specific service, run:

```bash
docker exec memcached-container pebble logs <service>
```

<a id="monitor-health-checks"></a>

# Monitor health checks with Pebble

Rocks may define health checks. To list the checks for the running container, run:

```bash
docker exec memcached-container pebble checks
```

To inspect the overall health of the container, run:

```bash
docker exec memcached-container pebble health
```

## Available versions

* [memcached-1.6 (Ubuntu 26.04)](https://github.com/canonical/memcached-rock/tree/1.6-26.04)
