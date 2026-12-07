---
name: validar-alteracao
description: Faça a revisão final de alterações neste backend antes da entrega, verificando escopo, consistência do diff, testes executados e documentação. Use ao concluir uma implementação ou correção.
---

# Validar e entregar alterações

1. Compare o diff com o pedido e os critérios de aceite. Confirme que não há alterações incidentais ou reformatação de arquivos sem relação com a tarefa.
2. Revise os caminhos afetados em conjunto: contrato REST/evento, domínio, persistência/migração, configuração e testes. Verifique compatibilidade e consistência entre eles.
3. Confira indentação e estilo dos arquivos alterados. Execute `git diff --check` para detectar whitespace inválido.
4. Consulte o resultado real da skill `testar-backend` ou execute as verificações necessárias. Separe claramente verificações aprovadas, falhas, não executadas e limitações ambientais.
5. Conclua com um resumo conciso dos arquivos ou áreas alteradas, decisões necessárias, comandos executados e limitações restantes.

Não amplie o escopo para resolver achados não relacionados. Registre-os como observações separadas se forem relevantes para a segurança ou correção da mudança.
