# Requisitos

## Requisitos Funcionais

- RF1: Cadastro de Usuário com nome, email, senha e papel (cliente/cabeleireiro).
- RF2: Login com emissão de token JWT.
- RF3: Listar serviços.
- RF4: Cabeleireiro pode criar/editar/remover serviços.
- RF5: Cabeleireiro registra horários disponíveis.
- RF6: Cliente cria agendamentos consumindo horários disponíveis.
- RF7: Listar compromissos por cliente/cabeleireiro.

## Requisitos Não Funcionais

- RNF1: Autenticação via JWT e proteção de rotas.
- RNF2: Documentação em OpenAPI/Swagger.
- RNF3: Persistência temporária (in-memory) — trocar por DB em produção.
- RNF4: Testes automatizados com Jest + Supertest.
- RNF5: Tempo de resposta razoável em ambiente local.
