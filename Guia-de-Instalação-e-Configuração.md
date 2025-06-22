# Guia de Instalação e Configuração

Este guia descreve os passos necessários para configurar e executar o projeto **Control Healthy** em um ambiente de desenvolvimento local.

### Pré-requisitos

Antes de começar, certifique-se de que você tem os seguintes softwares instalados:
* Um servidor web com suporte a PHP (ex: XAMPP, WAMP, MAMP ou Apache).
* PHP (versão 8.0 ou superior).
* Um sistema de gerenciamento de banco de dados MySQL ou MariaDB.

### Passo 1: Obter o Código-Fonte
Se você tem o Git instalado, pode clonar o repositório. Caso contrário, pode baixar o ZIP do projeto.

### Passo 2: Configurar o Banco de Dados
O sistema precisa de um banco de dados para armazenar todas as informações.

1.  Acesse seu gerenciador de banco de dados (como o phpMyAdmin).
2.  Crie um novo banco de dados. Você pode chamá-lo de `control_healthy`.
3.  Selecione o banco de dados recém-criado e vá para a aba "Importar".
4.  Faça o upload do arquivo `control_healthy (1).sql`, que está na raiz do projeto. Isso criará todas as tabelas e relacionamentos necessários.

### Passo 3: Configurar a Conexão
Para que o sistema consiga se comunicar com o banco de dados, você precisa informar as credenciais de acesso.

1.  Abra o arquivo `php/conexao.php` em um editor de código.
2.  Edite as seguintes variáveis com as suas informações locais:

    ```php
    $host = 'localhost';       // Geralmente não precisa mudar
    $usuario = 'root';         // Usuário do seu banco de dados
    $senha = '';               // Senha do seu banco de dados
    $banco = 'control_healthy'; // O nome do banco que você criou
    ```
3. Salve o arquivo.

### Passo 4: Acessar o Projeto
1.  Certifique-se de que seu servidor local (XAMPP, WAMP, etc.) está em execução.
2.  Mova a pasta do projeto para o diretório raiz do seu servidor (geralmente `htdocs` no XAMPP).
3.  Abra seu navegador e acesse o projeto, apontando para a pasta `html_css`. Exemplo: `http://localhost/Control-Healthy/html_css/index.html`

Pronto! O sistema deve estar funcionando em seu ambiente local.