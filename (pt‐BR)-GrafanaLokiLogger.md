**GrafanaLokiLogger** é uma biblioteca projetada para integração com [Loki](https://grafana.com/oss/loki/), desenvolvida pela [Grafana Labs](https://grafana.com/), permitindo o envio de *logs* para monitoramento e análise centralizado.

GrafanaLokiLogger utiliza o conceito de [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface), proporcionando aos desenvolvedores uma experiência intuitiva no uso da biblioteca. Projetada com foco na praticidade, a solução simplifica a integração com o [Loki](https://grafana.com/oss/loki/) e permite o envio de *logs* de forma estruturada e direta. 
Ideal para projetos que demandam monitoramento centralizado e escalabilidade, a solução combina flexibilidade e eficiência, atendendo às necessidades de sistemas modernos.

## ⚙️ Instalação

### Instalação Automatizada

Utilizando o [**Boss**](https://github.com/HashLoad/boss/releases/latest) (Dependency manager for Delphi) é possível instalar a biblioteca de forma automatizada.

```
boss install https://github.com/antoniojmsjr/GrafanaLokiLogger
```

### Instalação Manual

Se você optar por instalar manualmente, basta adicionar as seguintes pastas ao seu projeto, em *Project > Options > Delphi Compiler > Target > All Configurations > Search path*

```
..\GrafanaLokiLogger\Source
```

## ⚡️ Uso da biblioteca

Os exemplos estão disponíveis na pasta do projeto:

```
..\GrafanaLokiLogger\Samples
```

### Exemplos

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
        lMessage := Format('Level: %s - Erro: %s - %s', [lLevel.AsString, EGrafanaLokiLogger(E).ToString, E.QualifiedClassName])
      else
        lMessage := Format('Level: %s - Erro: %s - %s', [lLevel.AsString, E.Message, E.QualifiedClassName]);

      Application.MessageBox(PWideChar(lMessage), 'A T E N Ç Ã O', MB_OK + MB_ICONERROR);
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
