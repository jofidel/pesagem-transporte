---
name: implementar-backend
description: Implemente mudanças solicitadas neste backend Java/Quarkus, preservando os contratos, as regras de negócio e as tecnologias existentes. Use quando o pedido exigir alterar código, configuração ou banco de dados.
---

# Implementar alterações no backend

1. Leia o pedido e identifique comportamento esperado, limites de escopo e critérios de aceite. Leia as orientações aplicáveis em `AGENTS.md`.
2. Inspecione as classes, endpoints, entidades, configuração, migrações e testes que participam do fluxo. Não presuma que o estado atual corresponde a documentações antigas.
3. Trace o caminho da requisição/evento até a persistência e identifique validações, transações e efeitos concorrentes relevantes.
4. Implemente a menor mudança coerente com as camadas e tecnologias já usadas. Preserve contratos existentes, salvo quando o requisito pedir alteração.
5. Se precisar alterar o esquema, crie uma nova migração Flyway. Mantenha atualizados os testes afetados e encaminhe sua execução à skill `testar-backend`.
6. Revise o diff para remover mudanças acidentais e encaminhe o resultado à skill `validar-alteracao` antes de concluir.

Não reescreva áreas não relacionadas nem introduza dependências ou serviços sem necessidade demonstrável. Se faltar uma regra essencial, escolha uma solução compatível e explicite a decisão e seu impacto; pergunte ao usuário apenas quando a ambiguidade impedir uma implementação segura.
