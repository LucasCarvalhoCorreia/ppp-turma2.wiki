# Casos de Teste

Esta página descreve casos de teste detalhados (objetivo, pré-condições, passos, entrada, saída esperada, pós-condição, prioridade e severidade). Use estes casos para implementação de testes automatizados (Jest + Supertest) e testes manuais.

---

## CT-Auth-01 — Cadastro de usuário (happy path)
- Objetivo: validar que um novo usuário (cliente) pode ser cadastrado com sucesso.
- Pré-condição: nenhum usuário com o email informado existe.
- Passos:
	1. Enviar POST /auth/cadastrar com payload válido.
	2. Verificar resposta.
- Entrada (ex):
	```json
	{ "nome": "Joana", "email": "joana+ct1@example.com", "senha": "senha123", "papel": "cliente" }
	```
- Saída esperada:
	- Status: 201
	- Body: { id, nome, email, papel }
	- A senha não deve ser retornada no body.
- Pós-condição: usuário criado em `db.usuarios`.
- Prioridade: Alta — Severidade: Alta

---

## CT-Auth-02 — Cadastro com email duplicado (negativo)
- Objetivo: garantir que não seja possível criar dois usuários com o mesmo email.
- Pré-condição: um usuário com o email já existe.
- Passos:
	1. Criar usuário A.
	2. Tentar criar usuário B com o mesmo email.
- Entrada: payload com email duplicado.
- Saída esperada:
	- Status: 400
	- Body: { erro: 'Email já cadastrado' }
- Pós-condição: apenas o primeiro usuário existe.
- Prioridade: Alta — Severidade: Média

---

## CT-Auth-03 — Login válido
- Objetivo: verificar emissão de token JWT com credenciais válidas.
- Pré-condição: usuário cadastrado.
- Passos:
	1. POST /auth/login com email e senha corretos.
	2. Verificar token no corpo da resposta e decodificar seu payload (contém id e papel).
- Entrada:
	```json
	{ "email": "joana+ct1@example.com", "senha": "senha123" }
	```
- Saída esperada:
	- Status: 200
	- Body: { token }
	- Token JWT válido (verificar decodificação).
- Prioridade: Alta — Severidade: Alta

---

## CT-Auth-04 — Login inválido (negativo)
- Objetivo: garantir que credenciais inválidas retornem erro.
- Pré-condição: nenhum usuário com as credenciais fornecidas.
- Passos:
	1. POST /auth/login com credenciais inválidas.
- Saída esperada:
	- Status: 401
	- Body: { erro: 'Credenciais inválidas' }
- Prioridade: Alta — Severidade: Média

---

## CT-Serv-01 — Listar serviços
- Objetivo: listar serviços disponíveis.
- Pré-condição: pelo menos 0 ou mais serviços cadastrados.
- Passos: GET /servicos
- Saída esperada:
	- Status: 200
	- Body: array de objetos Servico com campos id, nome, duracao, preco, categoria, descricao.
- Prioridade: Média — Severidade: Baixa

---

## CT-Serv-07 — Obter serviço por ID (happy path)
- Objetivo: validar que é possível recuperar os dados de um serviço existente por seu `id`.
- Pré-condição: existe pelo menos um serviço cadastrado em `db.servicos` (ex.: criado via seed ou teste anterior).
- Passos:
	1. Fazer GET /servicos/{id} usando o `id` de um serviço existente.
	2. Verificar status e corpo da resposta.
- Entrada (ex): GET /servicos/<<id-existente>>
- Saída esperada:
	- Status: 200
	- Body: objeto Serviço com campos { id, nome, duracao, preco, categoria, descricao }
	- Os valores retornados devem coincidir com os armazenados em `db.servicos` para o id consultado.
- Pós-condição: nenhuma alteração no estado do sistema.
- Prioridade: Alta — Severidade: Alta

---

## CT-Serv-08 — Obter serviço por ID inexistente (negativo)
- Objetivo: garantir que solicitar um `id` inexistente retorne erro adequado.
- Pré-condição: o `id` consultado não existe em `db.servicos`.
- Passos:
	1. Fazer GET /servicos/{id} com um UUID válido mas que não seja de nenhum serviço cadastrado.
- Saída esperada:
	- Status: 404
	- Body: { erro: 'Serviço não encontrado' } (ou mensagem similar conforme implementação)
- Pós-condição: nenhuma alteração no estado do sistema.
- Prioridade: Média — Severidade: Média

---

## CT-Serv-09 — Obter serviço com ID malformado (negativo)
- Objetivo: garantir que IDs malformados sejam tratados como requisições inválidas.
- Pré-condição: nenhum requisito adicional.
- Passos:
	1. Fazer GET /servicos/{id} com um id que não seja um UUID válido (ex.: "abc123").
- Saída esperada:
	- Status: 400
	- Body: { erro: 'ID inválido' } (ou mensagem de validação apropriada)
- Observação: se a implementação atual não valida formato, o servidor pode retornar 404 — aceitar esse comportamento como alternativa, mas preferir validação explícita.
- Prioridade: Baixa — Severidade: Baixa

---

## CT-Serv-02 — Criar serviço (cabeleireiro) — happy path
- Objetivo: cabeleireiro cria um serviço.
- Pré-condição: cabeleireiro cadastrado e autenticado (token válido).
- Passos:
	1. POST /servicos com header Authorization: Bearer <token-cabeleireiro> e payload válido.
- Entrada:
	```json
	{ "nome": "Escova", "duracao": 40, "preco": 80, "categoria": "cabelo", "descricao": "Escova + finalização" }
	```
- Saída esperada:
	- Status: 201
	- Body: Servico criado com id.
- Pós-condição: novo serviço presente em `db.servicos`.
- Prioridade: Alta — Severidade: Alta

---

## CT-Serv-03 — Criar serviço sem token (negativo)
- Objetivo: validar proteção da rota de criação de serviços.
- Passos: POST /servicos sem header Authorization.
- Saída esperada:
	- Status: 401
	- Body: { erro }
- Prioridade: Alta — Severidade: Média

---

## CT-Serv-04 — Criar serviço com token de cliente (autorização)
- Objetivo: garantir que apenas cabeleireiros possam criar serviços.
- Pré-condição: cliente autenticado.
- Passos: POST /servicos com token de cliente.
- Saída esperada:
	- Status: 403
	- Body: { erro: 'Acesso negado: papel insuficiente' }
- Prioridade: Alta — Severidade: Alta

---

## CT-Serv-05 — Atualizar serviço (PUT)
- Objetivo: cabeleireiro atualiza preço/duração/descrição.
- Pré-condição: serviço existente e token do cabeleireiro.
- Passos:
	1. PUT /servicos/{id} com body contendo campos a atualizar.
- Saída esperada:
	- Status: 200 (se existe) + objeto atualizado
	- Status: 404 (se id não existe)
- Prioridade: Média — Severidade: Média

---

## CT-Serv-06 — Remover serviço (DELETE)
- Objetivo: cabeleireiro remove um serviço.
- Pré-condição: serviço existente e token do cabeleireiro.
- Passos: DELETE /servicos/{id}
- Saída esperada:
	- Status: 204 (se removido)
	- Status: 404 (se id não existe)
- Prioridade: Média — Severidade: Média

---

## CT-Hor-01 — Registrar horário disponível (cabeleireiro)
- Objetivo: cabeleireiro registra horários disponíveis para agendamento.
- Pré-condição: cabeleireiro autenticado.
- Passos: POST /cabeleireiros/horarios com { dataHora }
- Saída esperada: 201 + HorarioDisponivel criado
- Pós-condição: item adicionado em `db.horariosDisponiveis`.
- Prioridade: Alta — Severidade: Alta

---

## CT-Hor-02 — Listar horários de um cabeleireiro
- Objetivo: consultar horários públicos de um cabeleireiro.
- Pré-condição: nenhum.
- Passos: GET /cabeleireiros/horarios/{cabeleireiroId}
- Saída esperada: 200 + array de HorarioDisponivel

---

## CT-Hor-03 — Registrar horário com papel inválido (negativo)
- Objetivo: garantir que apenas usuários com papel `cabeleireiro` possam registrar horários disponíveis.
- Pré-condição: usuário autenticado com papel diferente de `cabeleireiro` (ex.: `cliente`).
- Passos:
	1. Autenticar como cliente e obter token.
	2. Fazer POST /cabeleireiros/horarios com header Authorization: Bearer <token-cliente> e body { dataHora }.
- Saída esperada:
	- Status: 403
	- Body: { erro: 'Acesso negado: papel insuficiente' } (ou mensagem equivalente de autorização)
- Pós-condição: nenhum horário novo deve ser adicionado a `db.horariosDisponiveis`.
- Prioridade: Alta — Severidade: Alta

---

## CT-Comp-01 — Agendar compromisso (happy path)
- Objetivo: cliente agenda serviço em horário disponível.
- Pré-condição: cliente autenticado; horário previamente registrado por cabeleireiro; serviço válido.
- Passos:
	1. POST /compromissos com token do cliente e body { cabeleireiroId, servicoId, dataHora }
	2. Verificar retorno e garantir remoção do horário de `db.horariosDisponiveis`.
- Saída esperada: 201 + Compromisso criado
- Pós-condição: horário removido de `db.horariosDisponiveis`; compromisso presente em `db.compromissos`.
- Prioridade: Alta — Severidade: Alta

---

## CT-Comp-02 — Agendar sem token (negativo)
- Objetivo: assegurar autenticação obrigatória para criar compromisso.
- Passos: POST /compromissos sem header Authorization.
- Saída esperada: 401

---

## CT-Comp-03 — Agendar horário indisponível
- Objetivo: garantir erro quando horário não está em `horariosDisponiveis`.
- Passos: POST /compromissos com dataHora não registrada
- Saída esperada: 400 + { erro: 'Horário não disponível' }

---

## CT-Comp-04 — Agendar com serviço inválido
- Objetivo: garantir validação do servicoId.
- Passos: POST /compromissos com servicoId inexistente
- Saída esperada: 400 + { erro: 'Serviço inválido' }

---

## CT-Comp-05 — Concorrência (dois clientes tentam agendar mesmo horário)
- Objetivo: simular duas requisições sequenciais/concorrentes para o mesmo horário e verificar que apenas uma é bem-sucedida.
- Pré-condição: horário disponível registrado.
- Passos:
	1. Cliente A agenda o horário (esperado: 201).
	2. Cliente B tenta agendar o mesmo horário (esperado: 400).
- Observação: o comportamento atômico real depende da persistência — em in-memory este teste simula chamadas sequenciais.

---

## CT-Comp-06 — Listar compromissos por usuário
- Objetivo: clientes veem seus compromissos; cabeleireiros veem compromissos agendados com eles.
- Passos: GET /compromissos com token
- Saída esperada: 200 + array filtrado pelo usuário autenticado

---

## CT-Security-01 — Token inválido / expirado
- Objetivo: verificar que tokens inválidos/expirados retornam 401.
- Passos: chamar rota protegida com Authorization: Bearer <token-inválido>
- Saída esperada: 401

---
