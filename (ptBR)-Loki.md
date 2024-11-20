</br>
<p align="center">
  <a href="https://github.com/user-attachments/assets/94f971f0-c131-4c82-9fe2-7cf737e0e874">
    <img alt="Loki" height="200" width="400" src="https://github.com/user-attachments/assets/94f971f0-c131-4c82-9fe2-7cf737e0e874">
  </a>
</p>
</br>

**Loki** é um sistema de agregação de logs projetado para armazenar e consultar logs.

Inspirado pelo Prometheus, Loki é projetado para ser uma alternativa leve e menos complexa em comparação com outras soluções de logging, como o Elasticsearch. É altamente eficiente no armazenamento e indexação de logs e se **integra de maneira nativa com o Grafana**, facilitando a criação de painéis de visualização de logs e métricas.

O projeto Loki foi iniciado no Grafana Labs em 2018 e anunciado na [KubeCon Seattle](https://kccna18.sched.com/event/GrXC/on-the-oss-path-to-full-observability-with-grafana-david-kaltschmidt-grafana-labs). Loki é lançado sob a licença AGPLv3.

### Características principais

- **Coleta e Armazenamento de Logs**:
    - Ao contrário de outras soluções de logs que indexam cada linha de log, o Loki adota uma abordagem mais leve. Ele usa **labels (rótulos)** para categorizar e filtrar os logs, o que reduz a necessidade de armazenar grandes volumes de dados de forma indexada, resultando em uma solução mais **eficiente**.
    - Logs podem ser coletados de várias fontes, como servidores, containers e clusters Kubernetes.
- **Integração com Grafana**:
    - Loki é projetado para se integrar perfeitamente com o Grafana, permitindo que os usuários visualizem métricas e logs diretamente nos painéis do Grafana. Essa integração simplifica o diagnóstico de problemas e a investigação de incidentes, proporcionando uma visão unificada e mais eficiente dos dados.
- **Uso de Labels para Busca e Organização de Logs**:
    - Em vez de indexar o conteúdo completo dos logs, o Loki utiliza **labels (rótulos)** para classificar e organizar os dados. Esses labels podem incluir informações como o nome do serviço, ambiente (produção, teste), ou o container que gerou o log.

### Aplicações

- **Monitoramento de Infraestruturas de Containers**: Ideal para ambientes que usam **Docker** e **Kubernetes**, o Loki facilita o rastreamento de logs de containers e a correlação com eventos de desempenho e saúde.
- **Diagnóstico e Resolução de Problemas**: Ao correlacionar logs e métricas, o Loki ajuda a identificar e resolver problemas rapidamente, oferecendo uma visão abrangente das operações do sistema.
- **Análise de Incidentes**: Logs são essenciais para entender o que ocorreu durante incidentes, e o Loki, em conjunto com o Grafana, permite uma análise rápida e eficiente de incidentes complexos.

### Links

**Understand labels**
https://grafana.com/docs/loki/latest/get-started/labels

**Logs in Explore**
https://grafana.com/docs/grafana/latest/explore/logs-integration

**Começando com logging e Grafana Loki**
https://grafana.com/pt-br/go/webinar/getting-started-with-logging-and-grafana-loki/?src=email&cnt=webinar-invite&camp=webinar-getting-started-with-logging-and-grafana-loki-latam-pt
