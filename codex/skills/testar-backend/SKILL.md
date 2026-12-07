---
name: testar-backend
description: Crie ou atualize testes e execute a verificação automatizada do backend Serasa Java/Quarkus. Use após alterações de comportamento, correções, regras de negócio ou quando o usuário pedir testes/verificação.
---

# Testar alterações do backend

1. Escolha testes que cubram o comportamento observável e os limites importantes da alteração. Prefira estender a suíte existente em `src/test/java` e reutilizar seus padrões.
2. Cubra resultados positivos e negativos relevantes, incluindo validações, estados inválidos, idempotência ou concorrência quando fizerem parte do requisito.
3. Execute primeiro o teste mais direcionado quando existir. Depois de uma alteração de código, execute a suíte padrão do projeto:

   ```bash
   ./mvnw test
   ```

4. O perfil padrão configura `skipITs=true`; portanto, `./mvnw test` executa a suíte Maven de testes, mas não deve ser descrito como execução de testes de integração empacotados. Se o pedido ou a mudança exigir o teste `*IT` em modo empacotado, execute `./mvnw verify -DskipITs=false` e relate dependências externas, falhas ou impossibilidade de execução.
5. Se um comando falhar, examine a causa e corrija problemas introduzidos pela mudança. Não esconda falhas com skips ou alterações de configuração sem justificativa. Se a falha for ambiental ou preexistente, registre evidência e limite o que pode ser afirmado.
6. Informe os comandos exatos executados e os resultados observados. Não afirme cobertura ou sucesso sem evidência do teste correspondente.

Não execute testes em solicitações apenas explicativas. Respeite pedidos explícitos para não rodar testes e deixe clara essa limitação na entrega.
