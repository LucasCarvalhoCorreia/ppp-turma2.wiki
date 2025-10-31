# Plano de Testes

## Objetivo
Validar regras de negócio, fluxos críticos e garantir que a API responda com os códigos e modelos esperados.

## Estratégia
- Testes unitários: services (authService, servicosService, compromissosService, cabeleireirosService).
- Testes de integração: endpoints (rota + controller + middleware) usando Supertest.
- Smoke tests: `/` e `/docs`.

## Fluxos principais a testar
1. Cadastro e login
2. Criação de serviço por cabeleireiro
3. Registro de horário e agendamento por cliente
4. Listagem de compromissos por cliente e cabeleireiro

## Ferramentas
- Jest
- Supertest

## Preparação do ambiente
- Exportar `app` sem `listen()` para permitir o Supertest
- Resetar `db` antes de cada teste (ou mockar o módulo)

## Critérios de sucesso
- Todos os testes passam com código de saída 0
- Cobertura mínima sugerida: 80%

