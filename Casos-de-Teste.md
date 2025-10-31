# Casos de Teste

Abaixo exemplos de casos de teste detalhados que devem ser transformados em testes automatizados.

## CT-Auth-01: Cadastro de usuário (happy path)
- Pré-condição: email não cadastrado
- Requisição: POST /auth/cadastrar
- Payload: { nome, email, senha, papel }
- Resultado esperado: 201 + corpo com { id, nome, email, papel } (sem senha)

## CT-Auth-02: Login
- Pré-condição: usuário cadastrado
- Requisição: POST /auth/login
- Payload: { email, senha }
- Resultado: 200 + { token }

## CT-Serv-01: Listar serviços
- GET /servicos -> 200 + array

## CT-Serv-02: Criar serviço sem token
- POST /servicos sem Authorization -> 401

## CT-Hor-01: Registrar horário
- POST /cabeleireiros/horarios com token de cabeleireiro -> 201

## CT-Comp-01: Agendar compromisso
- POST /compromissos com token de cliente e horário disponível -> 201 e horário removido

(Adicionar casos para PUT/DELETE/403/404/400)
