# Histórico de Bugs

Mantenha aqui os bugs encontrados, com reproduções, prioridade e status.

## BUG-001
- Título: Porta 3000 já em uso
- Descrição: Ao iniciar a aplicação, se a porta 3000 estiver ocupada, o servidor falha com erro EADDRINUSE.
- Status: investigado

## BUG-002
- Título: Senhas armazenadas em texto
- Descrição: Senhas são salvas em texto no banco em memória. Deve-se usar hashing (bcrypt).
- Status: aberto

(Adicione novos bugs conforme encontrados)
