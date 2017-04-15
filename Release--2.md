## RF01 O sistema deve solicitar ao responsável pelo laboratório o apagamento das luzes quando não houver usuários presentes

- [Num intervalo de 5 minutos, o servidor deve checar se há luzes acesas no laboratório](https://github.com/ESEGroup/IssuesMonitoring/issues/24)

- [Caso haja luzes acesas, o servidor recupera do repositório se existe algum usuário presente no laboratório](https://github.com/ESEGroup/IssuesMonitoring/issues/25)

- Caso não hava usuários presentes, servidor informa por e-mail ao responsável do laboratório que há luzes acesas

## RF02 O sistema deve notificar por e-mail os usuários autenticados no laboratório caso as condições de ambiente não estejam de acordo com a zona de conforto.

- [Manter registro de usuários do Issues Monitoring (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/11)

- [Alteração dos valores da zona de conforto (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/16)

- [Identificar anomalias e notificar usuários (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/15)

- [Solicitar encerramento dos serviços de um computador em caso de não conformidade com zona de conforto por 5 minutos] (https://github.com/ESEGroup/IssuesMonitoring/issues/29)

## RF03 O sistema deve gerar relatórios referentes às condições de ambiente dentro de intervalos de tempo especificados pelo usuário.

- [Analisar os dados das Condições de Ambiente (Web)](https://github.com/ESEGroup/IssuesMonitoring/issues/18)

- [Enviar dados ao Sistema Web para a exibição de gráficos e relatórios (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/17)

## RF04 O sistema deve gerar gráficos referentes às condições de ambiente dentro de intervalos de tempo especificados pelo usuário.

- [Analisar graficamente os dados das Condições de Ambiente (Web)](https://github.com/ESEGroup/IssuesMonitoring/issues/19)

- [Enviar dados ao Sistema Web para a exibição de gráficos e relatórios (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/17)

## RF04 O sistema deve armazenar registro de informações do Arduino
- [Registrar dados do Arduino no banco de dados](https://github.com/ESEGroup/IssuesMonitoring/issues/26)

- [Registrar ocorrências notificadas pelo Arduino](https://github.com/ESEGroup/IssuesMonitoring/issues/27)

## RF05 Tratar falhas dos outros componentes (MyDenox e Arduino)
- Servidor recebe notificação de falha em componente do sistema
- Servidor envia e-mail para responsável do laboratório informando falha em componente (qual é o componente) e requisitando que o problema seja resolvido


##RF06 Envio de mensagem customizada para usuário do sistema (Sistema Web)
- Responsável pelo laboratório envia o e-mail do usuário destinatário com o assunto e corpo da mensagem para o - - Servidor, utilizando o Sistema Web
- Servidor envia um e-mail para o destinatário com o assunto e corpo recebidos
