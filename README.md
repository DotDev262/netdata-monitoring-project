# Task 7: Monitor System Resources Using Netdata

This project demonstrates how to monitor system resources using Netdata, an open-source monitoring tool.

## Running Netdata with Docker

To run Netdata, you need to have Docker installed and running. The following command will start a Netdata container:

```bash
docker run -d --name=netdata -p 19999:19999 netdata/netdata
```

## Building and Running with Dockerfile

Alternatively, you can use the provided `Dockerfile` to build and run the Netdata container.

1.  **Build the Docker image:**
    ```bash
    docker build -t my-netdata .
    ```

2.  **Run the container:**
    ```bash
    docker run -d --name=my-netdata-container -p 19999:19999 my-netdata
    ```

## Accessing the Netdata Dashboard

Once the container is running, you can access the Netdata dashboard by navigating to the following URL in your web browser:

[http://localhost:19999](http://localhost:19999)

## Dashboard Screenshot

![Netdata Dashboard](screenshots/Screenshot%202025-10-02%20160020.png)

## What is Netdata?

Netdata is a free and open-source tool for real-time performance and health monitoring. It provides insights into system and application metrics, such as CPU usage, memory consumption, disk I/O, and network traffic.
