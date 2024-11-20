## Settings

Define as configurações da biblioteca, como URL, Timeout, Autenticação e etc.

| Parâmetro| Descrição | Obrigatório | Valor padrão |
|---|---|---|---|
| Reset | Permite inicializar todos os parâmetros com seus valores padrão, restaurando os parâmetros para o estado original. | NÃO | -- |
| URL | Define o endereço de acesso à API do Loki. Este parâmetro é essencial para estabelecer a comunicação com o serviço. | SIM | Vazio |
| Timeout | Define quanto tempo a conexão deve esperar por uma resposta antes de assumir que a comunicação falhou e gerar uma exceção. Esse valor é definido em milissegundos. | NÃO | 15000 |
| Proxy | Especifica os dados do proxy a serem utilizados na comunicação com a API do Loki. Este parâmetro é útil em ambientes onde o acesso à internet ou à rede é intermediado por um proxy. | NÃO | Vazio |