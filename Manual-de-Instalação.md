# Issues Monitoring

### Clonar o repositório

SSH:

`git clone git@github.com:ESEGroup/IssuesMonitoring.git`

HTTPS:

`git clone https://github.com/ESEGroup/IssuesMonitoring.git`

### Instalar python 3 e virtualenv

Ubuntu:

`sudo apt-get install python3 python3-pip virtualenv`

## Parser de E-mail

### Configurar

   Após clonar o repositório, renomeie *__config.py.example__* para *__config.py__*. No *__config.py__* edite:

```
DEBUG = True
```
   Em produção, mude `DEBUG` para `False`

```
USERNAME = ""
PASSWORD = ""
```

   Preencha os campos *__USERNAME__* e *__PASSWORD__* com as informações da conta de e-mail.
   
```
AUTH_TOKEN = ""
```

   Preencha o token de autenticação do parser com o mesmo valor configurado pelo servidor.
   
   
   Para criar um arquivo de log, basta definir a flag `LOG_FILE` com o caminho desejado.

## Executar

**Entre na pasta `parser`**

Geral:
`python3 run.py`
   
### Technologias 
 * [Python](https://www.python.org/) - Linguagem de programação
 * [IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol) - Protocolo de internet utilizado para a conexão com o servidor de e-mail.
 * [JSON](http://www.json.org/) - Padrão de codificação de dados utilizado para armazenar os dados obtidos dos e-mails.

## Servidor

### Instalar

**Entre na pasta `server`**

`python3 build.py`

### Configurar

Editar **config.py**

Mudanças necessárias (vazio não é aceito):

- 'token_parser' (necessário mudar para o mesmo no client do parser)

- 'email_password'

Em produção:

- 'debug' para False

- 'issues_monitoring' port de 8080 para 80 

## Executar

### Entrar na virtualenv

`source .env/bin/activate`

**Para sair da virtualenv basta executar:**

`deactivate`

### Executar

GNU/Linux:

`bash run`

Geral:

`env FLASK_APP=issues_monitoring/server.py flask run`