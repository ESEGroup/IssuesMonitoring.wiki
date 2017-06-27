# Arduino -> Servidor

## Envio de Medidas

Requisição HTTP POST. Dados devem estar em formato JSON, e conter endereço MAC, ID do laboratório, e os dados dos sensores.

Segue um modelo abaixo:

{"MAC":"AB:BB:CC:DD:EE","lab_id":1,"dados":[{"luz":0,"umidade":50,"sensacao_termica":23.0,"equipamentos":[{"id":1,"temperatura":20.0},{"id":2,"temperatura":21.5}]}]}