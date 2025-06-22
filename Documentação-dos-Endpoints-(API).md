# Documentação dos Endpoints (API)

Esta seção detalha todos os scripts PHP que funcionam como endpoints da API, recebendo requisições do front-end e retornando dados em formato JSON.

---

### Autenticação e Cadastro

#### `POST /php/cadastrar.php`
* **Descrição:** Registra um novo usuário (paciente ou médico).
* **Parâmetros de Entrada:** `nome`, `email`, `senha`, `tipo_usuario` ('paciente' ou 'medico').
* **Retorno (JSON):**
    * `{ "status": "success", "message": "Usuário cadastrado com sucesso!" }`
    * `{ "status": "error", "message": "E-mail já cadastrado." }`

#### `POST /php/login.php`
* **Descrição:** Autentica um usuário do tipo **paciente**.
* **Parâmetros de Entrada:** `email`, `senha`.
* **Retorno (JSON):**
    * `{ "status": "success" }`
    * `{ "status": "error", "message": "E-mail ou senha incorretos." }`

#### `POST /php/login_medico.php`
* **Descrição:** Autentica um usuário do tipo **médico**.
* **Parâmetros de Entrada:** `email`, `senha`.
* **Retorno (JSON):**
    * `{ "status": "success" }`
    * `{ "status": "error", "message": "E-mail ou senha incorretos." }`

---

### Funcionalidades do Paciente

#### `POST /php/registrar_pressao.php`
* **Descrição:** Registra uma nova medição de pressão para o paciente logado.
* **Parâmetros de Entrada:** `sistolica`, `diastolica`.
* **Retorno (JSON):**
    * `{ "status": "success", "message": "Pressão registrada com sucesso" }`
    * `{ "status": "error", "message": "..." }` (várias mensagens de erro possíveis)

#### `GET /php/paciente_dados.php`
* **Descrição:** Obtém os dados do paciente logado.
* **Parâmetros de Entrada:** Nenhum (usa a sessão).
* **Retorno (JSON):** Dados do paciente, incluindo nome, email, endereço e telefone.

#### `POST /php/paciente_dados.php`
* **Descrição:** Atualiza os dados do paciente logado.
* **Parâmetros de Entrada:** `nome`, `telefone`, `cep`, `rua`, `bairro`, `cidade`, `estado`.
* **Retorno (JSON):**
    * `{ "status": "success", "message": "Dados atualizados com sucesso!" }`
    * `{ "status": "error", "message": "Erro ao atualizar dados." }`

---

### Funcionalidades do Médico

#### `POST /php/associar_paciente.php`
* **Descrição:** Associa um paciente (via e-mail) ao médico logado.
* **Parâmetros de Entrada:** `email_paciente`.
* **Retorno (JSON):**
    * `{ "status": "success", "message": "Paciente associado com sucesso!" }`
    * `{ "status": "error", "message": "..." }`

#### `GET /php/medico_lista_pacientes.php`
* **Descrição:** Retorna a lista de pacientes associados ao médico logado.
* **Parâmetros de Entrada:** Nenhum (usa a sessão).
* **Retorno (JSON):** Um array de objetos, cada um representando um paciente.

#### `GET /php/paciente_grafico_dados.php`
* **Descrição:** Retorna os dados de pressão de um paciente específico para a montagem do gráfico.
* **Parâmetros de Entrada:** `paciente_id`, `periodo` ('daily', 'weekly', 'monthly').
* **Retorno (JSON):** Um objeto com dois arrays: `labels` (para o eixo X) e `data` (para o eixo Y).