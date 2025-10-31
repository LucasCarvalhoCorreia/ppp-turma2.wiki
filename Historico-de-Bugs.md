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

## BUG-003
- Título: Chave JWT fraca / padrão embutido
- Descrição: O serviço utiliza um segredo JWT padrão quando `process.env.JWT_SECRET` não está definido (`troque_esta_chave_em_producao`). Isso permite validar e forjar tokens se o código for exposto.
- Reproduzir: Iniciar a aplicação sem definir JWT_SECRET e decodificar tokens gerados; observar que o segredo é previsível no código.
- Prioridade: alta
- Status: aberto
- Mitigação sugerida: tornar obrigatório a configuração de `JWT_SECRET` em ambientes de produção, documentar e validar na inicialização; rotacionar chaves e usar secretos fortes.

## BUG-004
- Título: Falta de hashing de senhas (armazenamento em texto)
- Descrição: Senhas dos usuários são armazenadas em texto claro no DB em memória (`db.usuarios`). Isso foi reportado como BUG-002 mas merece passos e impacto claros.
- Reproduzir: Registrar usuário e inspecionar `db.usuarios` em tempo de execução.
- Prioridade: alta
- Status: aberto
- Mitigação sugerida: utilizar bcrypt para hashear senhas antes de salvar; nunca retornar a senha nas respostas; adicionar testes que garantam que senhas salvas não são iguais ao valor fornecido.

## BUG-005
- Título: Condição de corrida ao criar compromissos (double-booking)
- Descrição: `compromissosService.criar` busca índice do horário disponível e em seguida faz `splice` para removê-lo. Entre a busca e a remoção, múltiplas requisições concorrentes podem encontrar o mesmo horário e criar múltiplos compromissos para o mesmo slot.
- Reproduzir: Simular duas requisições praticamente simultâneas para `POST /compromissos` usando o mesmo `cabeleireiroId` e `dataHora` (por exemplo, com k6 ou autocannon); observar que podem ser criados 2 compromissos com o mesmo horário.
- Prioridade: alta
- Status: aberto
- Mitigação sugerida: aplicar trava/lock ao gravar horários (por exemplo via DB transacional) ou checagem atômica; ao menos, checar novamente após a inserção e falhar se conflito detectado.

## BUG-006
- Título: Validação fraca do formato de data/hora
- Descrição: O sistema aceita `dataHora` como string e compara por igualdade exata (`h.dataHora === dataHora`). Diferenças de timezone / formato podem impedir o match com horários disponíveis.
- Reproduzir: Registrar um horário em um formato ISO e tentar agendar com uma string equivalente em outro timezone/offset — encontrar que não combina.
- Prioridade: média
- Status: aberto
- Mitigação sugerida: normalizar `dataHora` para ISO 8601 (UTC) no servidor; validar com bibliotecas (ex.: date-fns, Luxon) e armazenar timestamps ou instantes normalizados.

## BUG-007
- Título: Falta de validação do papel do usuário referenciado (cabeleireiro)
- Descrição: Ao criar um compromisso, o `cabeleireiroId` passado não é validado contra `db.usuarios` para garantir que o id pertença a um usuário com `papel: 'cabeleireiro'`.
- Reproduzir: Tentar criar um compromisso usando `cabeleireiroId` que não existe ou que pertence a um cliente; comportamento atual pode resultar em compromisso com referência inválida.
- Prioridade: média
- Status: aberto
- Mitigação sugerida: validar que `cabeleireiroId` existe e que o usuário é do papel correto antes de criar o compromisso.

## BUG-008
- Título: Remover serviço não limpa compromissos existentes (referências órfãs)
- Descrição: `servicosService.remover` exclui o serviço mas não verifica ou bloqueia se existem compromissos que referenciam o `servicoId`, deixando compromissos órfãos.
- Reproduzir: Criar um compromisso para um serviço, depois `DELETE /servicos/:id` do mesmo serviço; listar compromissos e ver referências a `servicoId` inexistente.
- Prioridade: média
- Status: aberto
- Mitigação sugerida: impedir remoção de serviço se houver compromissos futuros vinculados, ou remover/atualizar compromissos em cascata (dependendo da regra de negócio).

## BUG-009
- Título: `servicosService.atualizar` não normaliza tipos (preço)
- Descrição: Ao atualizar um serviço, o campo `preco` não é convertido para número como feito na criação; isso deixa o dado potencialmente como string.
- Reproduzir: `PUT /servicos/:id` com `{ "preco": "120" }` e verificar que `servico.preco` fica string.
- Prioridade: baixa
- Status: aberto
- Mitigação sugerida: aplicar coerção (`Number(preco)`) ao atualizar, e validar limites/formatos.

## BUG-010
- Título: Ausência de limites/ratelimit em endpoints sensíveis (login)
- Descrição: Endpoints como `/auth/login` não possuem proteção contra ataques de força bruta (rate limiting) nem bloqueio após tentativas repetidas.
- Reproduzir: Enviar muitas tentativas de login com credenciais inválidas e observar ausência de limitação.
- Prioridade: média
- Status: aberto
- Mitigação sugerida: adicionar rate limiting (ex.: express-rate-limit), bloquear IPs temporariamente ou exigir CAPTCHA em fronteiras críticas.

## BUG-011
- Título: Falta de sanitização/validação de entrada em vários endpoints
- Descrição: Muitos endpoints aceitam entradas sem sanitização adicional (por exemplo `nome`, `descricao`, `dataHora`), abrindo possibilidade para dados inválidos e problemas de segurança.
- Reproduzir: Enviar payloads com campos inesperados ou com conteúdo malformado; observar que o servidor simplesmente os aceita (ou lança erro genérico).
- Prioridade: baixa
- Status: aberto
- Mitigação sugerida: aplicar validação de entrada (ex.: Joi, celebrate) e sanitização, retornar erros claros ao cliente.
