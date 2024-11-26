**GrafanaLokiLogger** is a library designed for integration with [Loki](https://grafana.com/oss/loki/), developed by [Grafana Labs](https://grafana.com/), enabling *log* delivery for centralized monitoring and analysis. 

GrafanaLokiLogger uses the [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface) concept to provide an intuitive and efficient experience for developers. Designed with a focus on practicality, the solution simplifies integration with [Loki](https://grafana.com/oss/loki/) and enables structured and straightforward *log* delivery. Ideal for projects requiring centralized monitoring and scalability, the solution combines flexibility and efficiency to meet the needs of modern systems.

## ⚙️ Installation

### Automated Installation

Using **[Boss](https://github.com/HashLoad/boss/releases/latest)** (Dependency manager for Delphi), it is possible to install the library automatically.

```
boss install https://github.com/antoniojmsjr/GrafanaLokiLogger
```

### Manual Installation

If you choose to install manually, simply add the following folders to your project, in *Project > Options > Delphi Compiler > Target > All Configurations > Search path*

```
..\GrafanaLokiLogger\Source
```

## ⚡️ Usage

The examples are available in the project folder:
```
..\GrafanaLokiLogger\Samples
```

### Examples

```delphi
Uses
  GrafanaLokiLogger, GrafanaLokiLogger.Types;
```

```delphi
var
  lLevel: TGrafanaLokiLoggerLevel;
  lMessage: string;
begin
  lLevel := TGrafanaLokiLoggerLevel.Info;

  try
    TGrafanaLokiLogger.Build
      .Settings
        .Reset
        .URL('http://localhost:3100')
      .&End
      .Labels
        .&Label('app', ExtractFileName(Application.ExeName))
        .&Label('id', 'B841653B-908D-42AF-A0B2-B7F40D1114B1')
        .&Label('custom', 'Delphi')
      .&End
      .Logs
        .Lines(lLevel)
          .Log('field', 'value')
          .Log('Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry''s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.')
        .&End
      .&End
      .Push;
  except
    on E: Exception do
    begin
      if E is EGrafanaLokiLogger then
        lMessage := Format('Level: %s - Error: %s - %s', [lLevel.AsString, EGrafanaLokiLogger(E).ToString, E.QualifiedClassName])
      else
        lMessage := Format('Level: %s - Error: %s - %s', [lLevel.AsString, E.Message, E.QualifiedClassName]);

      Application.MessageBox(PWideChar(lMessage), 'W A R N I N G', MB_OK + MB_ICONERROR);
    end;
  end;
end;
```

```delphi
Uses
  GrafanaLokiLogger, GrafanaLokiLogger.Types;
```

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
      .Lines(TGrafanaLokiLoggerLevel.Unknown).Log('Log 1').&End
      .Lines(TGrafanaLokiLoggerLevel.Critical).Log('Log 2').&End
      .Lines(TGrafanaLokiLoggerLevel.Error).Log('Log 3').&End
      .Lines(TGrafanaLokiLoggerLevel.Warning).Log('Log 4').&End
      .Lines(TGrafanaLokiLoggerLevel.Info).Log('Log 5').&End
      .Lines(TGrafanaLokiLoggerLevel.Debug).Log('Log 6').&End
      .Lines(TGrafanaLokiLoggerLevel.Trace).Log('Log 7').&End
    .&End
    .Push;
```
![image](https://github.com/user-attachments/assets/0ac15948-569e-48c5-bf05-b11a923acabc)