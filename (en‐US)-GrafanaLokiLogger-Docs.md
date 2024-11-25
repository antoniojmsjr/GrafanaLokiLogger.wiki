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
| Timeout | Defines how long the connection should wait for a response before assuming that the communication has failed and throwing an exception. This value is specified in milliseconds. | NO | 15000 |
| Proxy | Specifies the proxy details to be used for communication with the Loki API. This parameter is useful in environments where internet or network access is mediated by a proxy. | NO| EMPTY |
| Compression | Defines whether the data will be compressed before being sent to the Loki API. This option helps reduce the size of requests, optimizing bandwidth usage. | NO | FALSE |
| Authentication | Defines the authentication methods to be used for connecting to the Loki API. This parameter allows configuring different types of authentication, such as access tokens, API keys, or basic authentication. | NO | EMPTY |