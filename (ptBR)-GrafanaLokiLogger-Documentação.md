## Settings

Fornece uma interface de configuração da biblioteca, permitindo ajustar parâmetros essenciais, como URL, timeout, autenticação e outros. Essa funcionalidade oferece flexibilidade e praticidade para adaptar a biblioteca às necessidades de cada projeto.

| Parâmetro| Descrição | Obrigatório | Valor padrão |
|---|---|---|---|
| Reset | Permite inicializar todos os parâmetros com seus valores padrão, restaurando os parâmetros para o estado original. | NÃO | -- |
| URL | Define o endereço de acesso à API do Loki. Este parâmetro é essencial para estabelecer a comunicação com o serviço. | SIM | Vazio |
| Timeout | Define quanto tempo a conexão deve esperar por uma resposta antes de assumir que a comunicação falhou e gerar uma exceção. Esse valor é definido em milissegundos. | NÃO | 15000 |
| Proxy | Especifica os dados do proxy a serem utilizados na comunicação com a API do Loki. Este parâmetro é útil em ambientes onde o acesso à internet ou à rede é intermediado por um proxy. | NÃO | Vazio |
| Compression | Define o método de compressão utilizado para os dados enviados à API do Loki. Este parâmetro permite reduzir o tamanho das requisições, otimizando o uso de banda e melhorando a performance na transmissão de logs. | NÃO | False |
| Authentication | Define os métodos de autenticação a serem utilizados para se conectar à API do Loki. Este parâmetro permite configurar diferentes tipos de autenticação, como tokens de acesso, chaves API ou autenticação básica | NÃO | Vazio |
| Reset | Permite inicializar todos os parâmetros com seus valores padrão, restaurando os parâmetros para o estado original. | NÃO | -- |