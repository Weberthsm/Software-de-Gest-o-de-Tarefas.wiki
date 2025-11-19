# 🧩 Plano e Estratégia de Testes Adaptada  
**Baseado na ISO-29119-3**

---

## 1. Épico e Estimativa Geral de Esforço em Testes

| **Épico**                     | **Esforço** |
|-------------------------------|--------------|
| N/A                           | Alto        |

---

## 2. User Stories e Estimativa de Esforço em Testes

| **Código** | **Descrição**                        | **Esforço** |
|-------------|--------------------------------------|--------------|
| US01     | cadastro de Usuário                  | médio        |
| US02     | Login de Usuário                  | médio        |
| US03     | Cadastro de Tarefas                      | médio        |
| US04     | Editar Tarefas                      | Baixo        |
| US05     | Listar Tarefas                   | baixo        |
| US06     | Marcar Tarefa como Concluída                 | baixo        |

---

## 3. Condições de Teste e Camadas


## US01 — Cadastro de Usuário

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Validar preenchimento de todos os campos obrigatórios (nome, e-mail, senha) | Impedir cadastro quando houver campos obrigatórios ausentes | Web |
| 2 | Validar formato de e-mail | Impedir cadastro com e-mail inválido | Web |
| 3 | Garantir unicidade de e-mail | Impedir cadastro com e-mail já utilizado | API |
| 4 | Verificar política de senha (mín. 8 caracteres, letras e números) | Impedir cadastro com senha fora do requisito | Web |
| 5 | Confirmar senha igual à senha informada | Impedir cadastro quando confirmação não coincidir | Web |
| 6 | Armazenar senha de forma criptografada | Persistir senha criptografada | API |
| 7 | Redirecionar para tela de login após cadastro bem-sucedido | Exibir tela de login | Web |

---

## US02 — Login de Usuário

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Validar existência de usuário cadastrado | Impedir login para usuário inexistente | API |
| 2 | Validar combinação e-mail/senha | Impedir acesso com credenciais inválidas | API |
| 3 | Considerar senha armazenada de forma criptografada | Validar autenticação sem expor a senha | API |
| 4 | Estabelecer sessão/autorização após sucesso | Permitir acesso às funcionalidades do usuário | API |
| 5 | Exibir mensagem de erro clara no insucesso | Informar falha de autenticação sem vazar detalhes | Web |

---

## US03 — Cadastro de Tarefas

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Impedir cadastro sem título | Não realizar o cadastro | Web |
| 2 | Permitir cadastro com título válido | Realizar cadastro com sucesso | Web |
| 3 | Aceitar dados opcionais (descrição, data prevista) quando informados | Registrar tarefa com todos os dados válidos | Web |
| 4 | Permitir cadastro apenas com obrigatórios válidos | Realizar cadastro com sucesso | Web |
| 5 | Rejeitar data prevista anterior à data atual | Não realizar o cadastro | Web |
| 6 | Associar tarefa ao usuário autenticado | Registrar vínculo correto criador⇄tarefa | API |

---

## US04 — Editar Tarefas

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Restringir edição ao criador da tarefa | Impedir edição por outros usuários | API |
| 2 | Impedir remoção do título na edição | Bloquear salvamento sem título | Web |
| 3 | Atualizar metadado de “última modificação” | Registrar data/hora da alteração | API |
| 4 | Impedir mudança de status para “Concluída” via edição | Rejeitar alteração de status nesta funcionalidade | API |

---

## US05 — Listar Tarefas

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Restringir listagem às tarefas do usuário logado | Exibir somente tarefas do próprio usuário | API |
| 2 | Ordenar conforme regra definida (criação ou conclusão) | Exibir lista ordenada corretamente | Web |
| 3 | Filtrar por status disponível (pendente, concluída) | Exibir resultados conforme filtro aplicado | Web |
| 4 | Pesquisar tarefas pelo título | Exibir resultados compatíveis com o termo | Web |

---

## US06 — Marcar Tarefa como Concluída

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Restringir alteração de status ao criador | Impedir mudança por usuários não autorizados | API |
| 2 | Registrar data/hora ao concluir | Persistir timestamp de conclusão | API |
| 3 | Permitir alternar status entre “Pendente” e “Concluída” | Atualizar status conforme ação do usuário | API |
| 4 | Evidenciar status nas listagens | Exibir claramente o status atual | Web |




---

## 4. Missões de Teste Exploratório



# 💡 Ideias de Testes Exploratórios

## 1. Cadastro de Usuário
- Explore a funcionalidade **Cadastro de Usuário**,<br> com as heurísticas **Ataques de Tipos de Dados** e **Testes de Strings**, <br> para descobrir se o sistema lida corretamente com nomes longos, caracteres especiais e entradas com acentuação ou vazias.  

- Explore a funcionalidade **Cadastro de Usuário**,<br> com as heurísticas **CRUD** e **Siga os Dados**,<br> para descobrir se o sistema mantém a integridade entre usuário cadastrado e suas tarefas futuras.  

- Explore a funcionalidade **Cadastro de Usuário**,<br> com as heurísticas **Adote abordagem contrária** e **Falhas agrupadas**,<br> para descobrir se o sistema permite duplicação de usuários ou inconsistências quando há falhas simultâneas.  

---

## 2. Login de Usuário
- Explore a funcionalidade **Login de Usuário**,<br> com as heurísticas **Testes de Strings** e **Ataques de Tipos de Dados**,<br> para descobrir se o sistema é vulnerável a injeção de SQL ou manipulação de campos.  

- Explore a funcionalidade **Login de Usuário**,<br> com a heurística **Diferença de horários entre máquinas**,<br> para descobrir se autenticações falham por diferença de fuso horário ou sincronização.  

- Explore a funcionalidade **Login de Usuário**,<br> com a heurística **Interrupções**,<br> para descobrir se a sessão permanece consistente em caso de queda de rede ou reinício do servidor.  

---

## 3. Cadastro de Tarefas
- Explore a funcionalidade **Cadastro de Tarefas**,<br> com as heurísticas **Ataques de Tipos de Dados** e **Testes de Strings**,<br> para descobrir se o sistema aceita descrições de tarefas com formatos inesperados, tamanhos extremos ou caracteres especiais.  

- Explore a funcionalidade **Cadastro de Tarefas**,<br> com as heurísticas **CRUD** e **Siga os Dados**,<br> para descobrir se as tarefas se mantêm corretamente vinculadas ao usuário e status após operações de leitura, edição e exclusão.  

- Explore a funcionalidade **Cadastro de Tarefas**,<br> com a heurística **Sabedoria em Testes – Adote abordagem contrária**,<br> para descobrir se o sistema aceita tarefas com datas inválidas, como 31 de setembro, ou horários inconsistentes.  

---

## 4. Editar Tarefas
- Explore a funcionalidade **Editar Tarefas**,<br> com a heurística **Interrupções**, para descobrir se a API mantém a integridade dos dados quando há falha durante a atualização parcial (PATCH).  

- Explore a funcionalidade **Editar Tarefas**,<br> com as heurísticas **Falhas agrupadas** e **Adote abordagem contrária**,<br> para descobrir se múltiplas alterações simultâneas provocam inconsistências no status ou descrição da tarefa.  

---

## 5. Listar Tarefas
- Explore a funcionalidade **Listar Tarefas**,<br> com as heurísticas **Siga os Dados** e **CRUD**,<br> para descobrir se o sistema retorna apenas as tarefas associadas ao usuário autenticado e reflete corretamente as alterações.  

- Explore a funcionalidade **Listar Tarefas**,<br><br> com as heurísticas **Tempo limite (timeout)** e **Em máquina remota**,<br> para descobrir se o sistema lida corretamente com consultas lentas ou indisponíveis.  

- Explore a funcionalidade **Listar Tarefas**,<br> com a heurística **Falhas agrupadas**,<br> para descobrir se consultas de grande volume causam lentidão ou travamentos.  

---

## 6. Marcar Tarefa como Concluída
- Explore a funcionalidade **Marcar Tarefa como Concluída**,<br> com as heurísticas **CRUD** e **Protegido contra gravação**,<br> para descobrir se tarefas já concluídas podem ser reabertas indevidamente ou alteradas sem controle.  
- Explore a funcionalidade **Marcar Tarefa como Concluída**,<br> com a heurística **Adote abordagem contrária**,<br> para descobrir se é possível marcar como concluída uma tarefa inexistente ou de outro usuário.  
- Explore a funcionalidade **Marcar Tarefa como Concluída**,<br> com a heurística **Interrupções**,<br> para descobrir se o sistema registra o status corretamente quando a operação é interrompida.  




---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|--------|--------------------|
| **Segurança** | Deve utilizar tokens JWT para autenticação de usuários e controlar expiração do token | Retornar um token JWT quando usuários ativos autenticarem e impedir que usuários com tokens inválidos acessem recursos do sistema |
| **Performance** | As requisições devem ter resposta em até 700 ms | O tempo médio de resposta em condições normais de uso deve ser de até **700 ms** |

---

## 6. Automação de Testes

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Executar testes automatizados de cadastro de usuários e login de usuários | Todos os cenários devem passar com status esperado | API |
| 2  | Automatizar criação de pedidos válidos e inválidos | Retornar os códigos de status esperados conforme regra | API |

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|--------------|--------|
| Usuário ativo | Massa de teste | Weberth(QA)|Criado  |
| Usuário inativo | Massa de teste | Weberth(QA)| Criado |
| Pedido válido | Massa de teste | Weberth(QA) | Criado |
| Pedido inválido (produto inexistente) | Massa de teste | Weberth(QA) | Em criação |

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada | Situação atual |
|----|----------|---------|
|DF001 |permite cadastro de e-mail em formato inválido | API |Resolvido|
| | | API ||
