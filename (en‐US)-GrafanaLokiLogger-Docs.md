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