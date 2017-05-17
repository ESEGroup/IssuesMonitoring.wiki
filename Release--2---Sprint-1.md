# Dívida Técnica
### [Desenvolver Manuais de Instalação e de Usuário](https://github.com/ESEGroup/IssuesMonitoring/issues/50)
### Verificação de Consistência entre [MER](https://github.com/ESEGroup/IssuesMonitoring/blob/master/artefatos/DiagramaBancoDeDados_ISSUES.png) e [Diagrama de Classes](https://github.com/ESEGroup/IssuesMonitoring/blob/master/artefatos/DiagramaClasses_ISSUES.png)
### Testes
- Planejamento de Testes
- Especificação de casos e roteiros de Testes Funcionais
- Execução/Automatização (testes unitários e sistemas) e Report dos testes;
<br>

# Melhorias
#### [Modificar template do ISSUES Monitoring](https://github.com/ESEGroup/IssuesMonitoring/issues/45)
#### [Modificações na página ISSUES](https://github.com/ESEGroup/IssuesMonitoring/issues/47)
#### [Acrescentar identificação do laboratório nos dados recolhidos pelo Parser](https://github.com/ESEGroup/IssuesMonitoring/issues/46)

<br>

# Requisitos
## RF02 O sistema deve notificar por e-mail os usuários autenticados no laboratório caso as condições de ambiente não estejam de acordo com a zona de conforto. (Os dados não serão obtidos diretamente do arduido nessa sprint)
- ~~[Manter registro de usuários do Issues Monitoring (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/11)~~
- ~~[Alteração dos valores da zona de conforto (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/16)~~
- [Registrar dados do Arduino no banco de dados (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/26)
- [Identificar anomalias e notificar usuários (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/15)
- ~~[Integrar sensores no Arduino (Arduino)](https://github.com/ESEGroup/IssuesMonitoring/issues/2)~~
- ~~[Ler as medidas dos sensores (Arduino)](https://github.com/ESEGroup/IssuesMonitoring/issues/4)~~
- ~~[Calcular média aritmética das medidas do sensor (Arduino)](https://github.com/ESEGroup/IssuesMonitoring/issues/31)~~
- [Envio das medidas para o servidor (Arduino)](https://github.com/ESEGroup/IssuesMonitoring/issues/48)
- [Falha de comunicação com o servidor (Arduino)](https://github.com/ESEGroup/IssuesMonitoring/issues/49)

## RF05 O sistema deve notificar ao responsável do laboratório para que ele apague as luzes caso não existam usuários presentes. (Os dados não serão obtidos diretamente do arduido nessa sprint)
- ~~[Manter registro de usuários do Issues Monitoring (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/11)~~
- [Identificar se há luz acesa e notificar responsável (Servidor)](https://github.com/ESEGroup/IssuesMonitoring/issues/25)

## RF09 O sistema deve permitir a edição do registro de usuários do laboratório.

## RF10 O sistema deve permitir edição do registro de usuários do sistema Issues Monitoring.
