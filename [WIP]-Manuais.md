## Manual de cadastramento de novos usuários do laboratório
Todo novo usuário do laboratório (aluno de IC, Mestrado, Doutorado, Professor) deve ser cadastrado tanto na Plataforma MyDenox como no IssuesMonitoring. A seguir, o passo-a-passo de como fazê-lo:

- Cadastrar o novo usuário no [MyDenox](https://my.denox.com.br/#/), com seu nome completo (Ex: Guilherme Horta Travassos) e sua impressão digital.

- Criar regras para o envio de email de entrada e saída no MyDenox.

  - **MODELO**:
  1. Ação: Notificar pessoas (via email) - Selecionar "Projeto Issues Monitoring". Escrever a mensagem "[evento-lab_id-user_id]" Ex: [IN-LENS_ESE-ghor]
  2. Quando Aplicar?: Selecionar "Quando uma pessoa registrar acesso" e escolher "Presença/Ausência" e a pessoa, de acordo com a mensagem escolhida na ação.
  3. Renomear a regra de acordo com a ação escolhida (Ex: Entrada ghor) e salvar

- Cadastrar o novo usuário do laboratório no Sistema, clicando em "Cadastrar Usuário Laboratório", preenchendo o user_id igual ao da mensagem da regra criada acima.

- O sistema está pronto para receber dados sobre o novo usuário e poderá notificá-lo quando necessário