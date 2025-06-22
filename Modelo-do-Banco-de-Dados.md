# Modelo do Banco de Dados

Esta página descreve a estrutura do banco de dados `control_healthy`, detalhando o propósito de cada tabela e seus principais campos.

### Tabela `usuarios`
Armazena as informações de login para todos os usuários do sistema.

* `id`: Chave primária (INT, AUTO_INCREMENT).
* `nome`: Nome completo do usuário (VARCHAR).
* `email`: E-mail de login, deve ser único (VARCHAR).
* `senha`: Senha do usuário, armazenada com hash (VARCHAR).
* `tipo`: Enum que define o tipo de usuário ('paciente', 'medico', 'admin').
* `data_cadastro`: Data e hora do registro (TIMESTAMP).

### Tabela `informacoes_paciente`
Armazena dados adicionais específicos dos pacientes.

* `id`: Chave primária (INT, AUTO_INCREMENT).
* `usuario_id`: Chave estrangeira que referencia `usuarios.id`.
* `endereco`: Endereço completo, armazenado como JSON (VARCHAR).
* `telefone`: Telefone de contato do paciente (VARCHAR).

### Tabela `registros_pressao`
A tabela principal do sistema, armazena todas as medições de pressão arterial dos pacientes.

* `id`: Chave primária (INT, AUTO_INCREMENT).
* `paciente_id`: Chave estrangeira que referencia `usuarios.id`.
* `data_hora`: Data e hora exatas da medição (TIMESTAMP).
* `sistolica`: Valor da pressão sistólica (INT).
* `diastolica`: Valor da pressão diastólica (INT).

### Tabela `medico_paciente`
Tabela de ligação que cria a relação Muitos-para-Muitos entre médicos e pacientes.

* `medico_id`: Chave estrangeira que referencia `usuarios.id` (de um usuário com `tipo='medico'`).
* `paciente_id`: Chave estrangeira que referencia `usuarios.id` (de um usuário com `tipo='paciente'`).
* A combinação de (`medico_id`, `paciente_id`) é a chave primária, garantindo que a mesma associação não seja criada duas vezes.