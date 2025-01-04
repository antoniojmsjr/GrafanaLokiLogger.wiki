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

Fornece uma interface de configuração da biblioteca, permitindo ajustar parâmetros essenciais, como URL, timeout, autenticação e outros. Essa funcionalidade oferece flexibilidade e praticidade para adaptar a biblioteca às necessidades de cada projeto.

| Parâmetro| Descrição | Obrigatório | Valor padrão |
|---|---|---|---|
| Reset | Permite inicializar todos os parâmetros com seus valores padrão, restaurando os parâmetros para o estado original. | NÃO | -- |
| URL | Define o endereço de acesso à API do Loki. Este parâmetro é essencial para estabelecer a comunicação com o serviço. | SIM | VAZIO |
| Timeout | Define quanto tempo a conexão deve esperar por uma resposta antes de assumir que a comunicação falhou e gerar uma exceção. Esse valor é definido em milissegundos. | NÃO | 15000 |
| Proxy | Especifica os dados do proxy a serem utilizados na comunicação com a API do Loki. Este parâmetro é útil em ambientes onde o acesso à internet ou à rede é intermediado por um proxy. | NÃO | VAZIO |
| Compression | Define se os dados serão comprimidos antes de serem enviados para a API do Loki. Esta opção ajuda a reduzir o tamanho das requisições, otimizando o uso de banda. | NÃO | FALSE |
| Authentication | Define os métodos de autenticação a serem utilizados para se conectar à API do Loki. Este parâmetro permite configurar diferentes tipos de autenticação, como tokens de acesso, chaves API ou autenticação básica. | NÃO | VAZIO |

## Labels

É uma interface fundamental para a biblioteca, pois permite a definição de metadados associados aos logs enviados. Esses rótulos são informações obrigatórias e essenciais para organizar, filtrar e consultar os logs dentro do Grafana.

<p align="center">
  <a href="https://github.com/user-attachments/assets/67555453-daae-40ee-ab90-d704e9641579">
    <img alt="GrafanaLokiLogger" height="150" width="600" src="https://github.com/user-attachments/assets/67555453-daae-40ee-ab90-d704e9641579">
  </a>
</p>
<br>

| Funcionalidade | Descrição | Obrigatório |
|---|---|---|
| Clear | Limpa a lista de labels existentes, permitindo que novos labels sejam inseridos. | NÃO |
| Label| Funcionalidade essencial para a biblioteca, onde são definidos os valores dos labels, especificando o **nome** e o **valor** de cada um. Essa configuração permite a categorização e a organização eficiente dos logs, facilitando a filtragem e a consulta dentro do Grafana. | SIM |

> [!WARNING]
> Existem restrições para a definição dos nomes dos labels, as quais devem ser seguidas para garantir a compatibilidade e o correto funcionamento no Loki e podem ser consultadas no link [Understand labels](https://grafana.com/docs/loki/latest/get-started/labels).

## Logs

É uma interface fundamental para a biblioteca, permitindo o envio de múltiplos registros de log em uma única requisição. Com essa funcionalidade, é possível agrupar e organizar diversos eventos de log, otimizando a comunicação com a API do Loki.

| Funcionalidade | Descrição | Obrigatório |
|---|---|---|
| Clear | Limpa a lista de logs existentes, permitindo que novos logs sejam inseridos. | NÃO |
| Lines| Cria um registro de log passando o tipo `TGrafanaLokiLoggerLevel`. A partir desse ponto, os logs podem ser adicionados, permitindo o envio de múltiplos registros com diferentes níveis de severidade(como 'Info', 'Warning', 'Error', etc.) | SIM |

### Log
É a interface responsável pela identificação do registro de log. Através dessa interface, é possível informar textos livres, campos chave-valor e até objetos JSON.

| Funcionalidade | Descrição | Obrigatório |
|---|---|---|
| Log(const Text: string) | Registra um log passando um texto qualquer. Esse método permite o envio de mensagens livres. | OPCIONAL |
| Log(const Field: string; const Value: string) | Registra um log passando campos chave-valor. Esse método permite adicionar informações estruturadas ao registro de log, facilitando a filtragem e análise posterior com base nos campos definidos. | OPCIONAL |
| Log(const JSONObject: TJSONObject) | Registra um log passando um objeto JSON. Esse método permite o envio de logs estruturados em formato JSON. | OPCIONAL |

## Push

Funcionalidade principal da biblioteca, responsável por enviar os logs para a API do Loki. Através desse procedimento, os registros de log são transmitidos de forma eficiente e organizadas.

> [!WARNING]
> O procedimento **Push** retorna uma exceção do tipo `EGrafanaLokiLogger` em caso de falha. Caso contrário, a requisição à API foi executada com sucesso.

## Buildinfo
Função que retorna as informações sobre a versão e o estado de compilação da instância do Loki em execução. 

* Versão do Loki: Identifica a versão específica do Loki que está em execução.
* Dados de compilação: Informações sobre o momento da compilação, como o timestamp e as opções utilizadas para compilar.
* Informações de commit: Detalhes sobre o commit no qual a build foi baseada, incluindo o hash do commit e, às vezes, a branch.

> [!WARNING]
> O procedimento **Buildinfo** retorna uma exceção do tipo `EGrafanaLokiLogger` em caso de falha. Caso contrário, retorna a interface `IGrafanaLokiLoggerBuildinfo` com as informações de versão e o estado de compilação da instância do Loki em execução.

![image](https://github.com/user-attachments/assets/b1e6cc5a-1b08-4541-b94e-27aed2bd12b2)
