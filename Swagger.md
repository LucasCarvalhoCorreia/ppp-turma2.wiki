# Swagger

A especificação OpenAPI está em `resources/swagger.yaml` no repositório principal. Ela descreve os modelos (Usuario, Servico, Compromisso, HorarioDisponivel) e todos os endpoints.

A documentação interativa é servida pelo endpoint `/docs` (Swagger UI).

Sugestões:
- Mantenha o `resources/swagger.yaml` sincronizado com mudanças de rota.
- Opcional: gerar clientes ou mock servers a partir do swagger para facilitar testes.
