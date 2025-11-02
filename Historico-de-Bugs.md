# Histórico de Bugs

Mantenha aqui os bugs encontrados, com reproduções, prioridade e status.

## BUG-001
- Título: Porta 3000 já em uso
- Descrição: Ao iniciar a aplicação, se a porta 3000 estiver ocupada, o servidor falha com erro EADDRINUSE.

## BUG-002
- Título: Senhas armazenadas em texto
- Descrição: Senhas são salvas em texto no banco em memória. Deve-se usar hashing (bcrypt).

(Adicione novos bugs conforme encontrados)

## BUG-003
- Título: Condição de corrida ao criar compromissos (double-booking)
- Descrição: `compromissosService.criar` busca índice do horário disponível e em seguida faz `splice` para removê-lo. Entre a busca e a remoção, múltiplas requisições concorrentes podem encontrar o mesmo horário e criar múltiplos compromissos para o mesmo slot.
- Reproduzir: Simular duas requisições praticamente simultâneas para `POST /compromissos` usando o mesmo `cabeleireiroId` e `dataHora` (por exemplo, com k6 ou autocannon); observar que podem ser criados 2 compromissos com o mesmo horário.
- Prioridade: alta
- Mitigação sugerida: aplicar trava/lock ao gravar horários (por exemplo via DB transacional) ou checagem atômica; ao menos, checar novamente após a inserção e falhar se conflito detectado.

## BUG-004
- Título: Validação fraca do formato de data/hora
- Descrição: O sistema aceita `dataHora` como string e compara por igualdade exata (`h.dataHora === dataHora`). Diferenças de timezone / formato podem impedir o match com horários disponíveis.
- Reproduzir: Registrar um horário em um formato ISO e tentar agendar com uma string equivalente em outro timezone/offset — encontrar que não combina.
- Prioridade: média
- Mitigação sugerida: normalizar `dataHora` para ISO 8601 (UTC) no servidor; validar com bibliotecas (ex.: date-fns, Luxon) e armazenar timestamps ou instantes normalizados.

## BUG-005
- Título: Falta de validação do papel do usuário referenciado (cabeleireiro)
- Descrição: Ao criar um compromisso, o `cabeleireiroId` passado não é validado contra `db.usuarios` para garantir que o id pertença a um usuário com `papel: 'cabeleireiro'`.
- Reproduzir: Tentar criar um compromisso usando `cabeleireiroId` que não existe ou que pertence a um cliente; comportamento atual pode resultar em compromisso com referência inválida.
- Prioridade: média
- Mitigação sugerida: validar que `cabeleireiroId` existe e que o usuário é do papel correto antes de criar o compromisso.

## BUG-006
- Título: Remover serviço não limpa compromissos existentes
- Descrição: `servicosService.remover` exclui o serviço mas não verifica ou bloqueia se existem compromissos que referenciam o `servicoId`, deixando compromissos órfãos.
- Reproduzir: Criar um compromisso para um serviço, depois `DELETE /servicos/:id` do mesmo serviço; listar compromissos e ver referências a `servicoId` inexistente.
- Prioridade: média
- Mitigação sugerida: impedir remoção de serviço se houver compromissos futuros vinculados, ou remover/atualizar compromissos em cascata (dependendo da regra de negócio).

## BUG-007
- Título: `servicosService.atualizar` não normaliza tipos (preço)
- Descrição: Ao atualizar um serviço, o campo `preco` não é convertido para número como feito na criação; isso deixa o dado potencialmente como string.
- Reproduzir: `PUT /servicos/:id` com `{ "preco": "120" }` e verificar que `servico.preco` fica string.
- Prioridade: baixa
- Mitigação sugerida: aplicar coerção (`Number(preco)`) ao atualizar, e validar limites/formatos.

## BUG-008
- Título: Falta de sanitização/validação de entrada em vários endpoints
- Descrição: Muitos endpoints aceitam entradas sem sanitização adicional (por exemplo `nome`, `descricao`, `dataHora`), abrindo possibilidade para dados inválidos e problemas de segurança.
- Reproduzir: Enviar payloads com campos inesperados ou com conteúdo malformado; observar que o servidor simplesmente os aceita (ou lança erro genérico).
- Prioridade: baixa
- Mitigação sugerida: aplicar validação de entrada (ex.: Joi, celebrate) e sanitização, retornar erros claros ao cliente.
