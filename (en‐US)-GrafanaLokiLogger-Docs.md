```delphi
  TGrafanaLokiLogger.Build
    .Settings
      .Reset
      .URL('http://localhost:3100')
    .&End
    .Labels
      .&Label('app', ExtractFileName(Application.ExeName))
    .&End
    .Logs
      .Lines(TGrafanaLokiLoggerLevel.Info)
        .Log('Texto livre')
        .Log('Chave', 'Valor')
        .Log(TJSONObject)
      .&End
    .&End
    .Push;
```

## Settings

Provides a configuration interface for the library, allowing essential parameters such as URL, timeout, authentication, and others to be adjusted.
This functionality offers flexibility and ease of use, allowing the library to be adapted to the specific requirements of each project.

| Parameter | Description | Required | Default Value |
|---|---|---|---|
| Reset | Allows initializing all parameters with their default values, restoring the parameters to their original state. | -- | -- |
| URL | Defines the access address for the Loki API. This parameter is essential for establishing communication with the service. | YES | EMPTY |
| Timeout | Defines how long the connection should wait for a response before assuming that the communication has failed and throwing an exception. This value is specified in *milliseconds*. | NO | 15000 |
| Proxy | Specifies the proxy details to be used for communication with the Loki API. This parameter is useful in environments where internet or network access is mediated by a proxy. | NO| EMPTY |
| Compression | Defines whether the data will be compressed before being sent to the Loki API. This option helps reduce the size of requests, optimizing bandwidth usage. | NO | FALSE |
| Authentication | Defines the authentication methods to be used for connecting to the Loki API. This parameter allows configuring different types of authentication, such as access tokens, API keys, or basic authentication. | NO | EMPTY |

## Labels

It is a fundamental interface for the library, as it allows the definition of metadata associated with the logs sent. These labels are mandatory and essential for organizing, filtering, and querying logs within Grafana.

<p align="center">
  <a href="https://github.com/user-attachments/assets/67555453-daae-40ee-ab90-d704e9641579">
    <img alt="GrafanaLokiLogger" height="150" width="600" src="https://github.com/user-attachments/assets/67555453-daae-40ee-ab90-d704e9641579">
  </a>
</p>
<br>

| Feature | Description | Required |
|---|---|---|
| Clear | Clears the existing list of labels, allowing new labels to be added. | NO |
| Label| An essential feature for the library, where the values of the labels are defined by specifying the **name** and **value** of each one. This configuration enables efficient categorization and organization of logs, facilitating filtering and querying within Grafana. | YES |

> [!WARNING]
> There are restrictions for defining label names, which must be followed to ensure compatibility and proper functionality in Loki. These guidelines can be consulted at the link [Understand labels](https://grafana.com/docs/loki/latest/get-started/labels).

## Logs

It is a fundamental interface for the library, allowing the sending of multiple log entries in a single request. With this functionality, it is possible to group and organize various log events, optimizing communication with the Loki API.

| Feature | Description | Required |
|---|---|---|
| Clear | Clears the existing list of logs, allowing new logs to be added. | NO |
| Lines| Creates a log entry by passing the `TGrafanaLokiLoggerLevel` type. From this point, logs can be added, allowing multiple entries to be sent with different severity levels (such as 'Info', 'Warning', 'Error', etc.). | YES |

### Log
It is the interface responsible for identifying the log entry. Through this interface, it is possible to provide free text, key-value fields, and even JSON objects.

| Feature | Description | Required |
|---|---|---|
| Log(const Text: string) | Logs a message by passing any text. This method allows sending free-form messages. | OPTIONAL |
| Log(const Field: string; const Value: string) | Logs a message by passing key-value fields. This method allows adding structured information to the log entry, making it easier to filter and analyze later based on the defined fields. | OPTIONAL |
| Log(const JSONObject: TJSONObject) | Logs a message by passing a JSON object. This method enables sending structured logs in JSON format. | OPTIONAL |

## Push

The core functionality of the library, responsible for sending logs to the Loki API. Through this process, log entries are transmitted efficiently and in an organized manner.

> [!WARNING]
> The **Push** procedure raises an exception of type `EGrafanaLokiLogger` in case of failure. Otherwise, the API request is executed successfully.

## Buildinfo
Function that returns information about the version and compilation state of the running Loki instance. 

* Loki Version: Identifies the specific version of Loki that is running.
* Build Data: Information about the build time, such as the timestamp and the options used during the build.
* Commit Information: Details about the commit the build is based on, including the commit hash and sometimes the branch.

> [!WARNING]
> The **Buildinfo** procedure returns an exception of type `EGrafanaLokiLogger` on failure. Otherwise, it returns the `IGrafanaLokiLoggerBuildinfo` interface with the version information and build state of the running Loki instance.

![image](https://github.com/user-attachments/assets/b1e6cc5a-1b08-4541-b94e-27aed2bd12b2)
