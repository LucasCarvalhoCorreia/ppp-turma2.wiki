# Critérios de Aceite

- Endpoints devem corresponder aos schemas do Swagger (`resources/swagger.yaml`).
- Rotas protegidas devem exigir token válido: retornar 401 quando ausente e 403 quando papel insuficiente.
- Agendamento só pode ocorrer se o horário estiver listados em `horariosDisponiveis`.
- Criar/editar/remover serviços apenas por `cabeleireiro`.
- Respostas devem usar os códigos HTTP esperados (200, 201, 204, 400, 401, 403, 404).
- Documentação `/docs` deve estar acessível.
