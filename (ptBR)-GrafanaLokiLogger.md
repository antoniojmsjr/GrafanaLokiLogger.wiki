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
