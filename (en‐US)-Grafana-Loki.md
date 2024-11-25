</br>
<p align="center">
  <a href="https://github.com/grafana/loki/blob/main/docs/sources/logo_and_name.png">
    <img alt="Loki" height="200" width="400" src="https://github.com/grafana/loki/blob/main/docs/sources/logo_and_name.png">
  </a>
</p>
</br>

**Loki** is a log aggregation system designed to store and query logs.

Inspired by Prometheus, Loki is designed to be a lightweight and less complex alternative to other logging solutions, such as Elasticsearch. It is highly efficient in storing and indexing logs and **natively integrates with Grafana**, making it easier to create dashboards for visualizing logs and metrics.

The Loki project was initiated at Grafana Labs in 2018 and announced at [KubeCon Seattle](https://kccna18.sched.com/event/GrXC/on-the-oss-path-to-full-observability-with-grafana-david-kaltschmidt-grafana-labs). Loki is released under the AGPLv3 license.

### Key Features

- **Log Collection and Storage**:  
    - Unlike other logging solutions that index each log line, Loki adopts a lighter approach. It uses **labels** to categorize and filter logs, reducing the need to store large volumes of indexed data, resulting in a more **efficient** solution.  
    - Logs can be collected from various sources, such as servers, containers, and Kubernetes clusters.  
- **Integration with Grafana**:  
    - Loki is designed to seamlessly integrate with Grafana, allowing users to view both metrics and logs directly within Grafana dashboards. This integration simplifies problem diagnosis and incident investigation, providing a unified and more efficient view of data.  
- **Use of Labels for Log Search and Organization**:  
    - Instead of indexing the full content of logs, Loki uses **labels** to classify and organize the data. These labels can include information like the service name, environment (production, testing), or the container that generated the log.

### Applications

- **Container Infrastructure Monitoring**: Ideal for environments using **Docker** and **Kubernetes**, Loki simplifies container log tracking and correlating them with performance and health events.  
- **Detection and Troubleshooting**: By correlating logs and metrics, Loki helps identify and resolve issues quickly, providing a comprehensive view of system operations.  
- **Incident Analysis**: Logs are essential for understanding what occurred during incidents, and Loki, combined with Grafana, enables quick and efficient analysis of complex incidents.

### Links

**Understand labels**
https://grafana.com/docs/loki/latest/get-started/labels

**Logs in Explore**
https://grafana.com/docs/grafana/latest/explore/logs-integration

**How to Get Started with Loki | Zero to Hero: Loki | Grafana**
https://youtu.be/1uk8LtQqsZQ?si=w_sh29p-34HdtMGi
