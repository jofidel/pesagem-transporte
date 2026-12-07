# Orientações do repositório

Este repositório contém o backend de pesagem e transporte de grãos. Preserve o escopo solicitado e a arquitetura existente: Java 21, Quarkus, REST/Jackson, Hibernate ORM com Panache/JPA, PostgreSQL, Flyway e Kafka via SmallRye Reactive Messaging. Antes de alterar código, leia a skill pertinente em `codex/skills/`.

## Fluxo de trabalho

- Para alterações de código, siga `codex/skills/implementar-backend/SKILL.md`.
- Para criar ou ajustar cobertura automatizada, siga `codex/skills/testar-backend/SKILL.md`.
- Antes de concluir uma alteração, siga `codex/skills/validar-alteracao/SKILL.md`.
- Para arquitetura cloud ou infraestrutura como código, delegue ao agente customizado `devops` e siga `codex/skills/arquitetura-cloud-infra/SKILL.md`.
- Em solicitações exclusivamente explicativas, não implemente mudanças nem rode testes sem necessidade.

## Convenções do projeto

- Faça a menor alteração que resolva o pedido e mantenha compatibilidade com os contratos atuais, salvo requisito explícito em contrário.
- Localize primeiro as regras e integrações existentes em `src/main/java`, as migrações em `src/main/resources/db/migration` e a cobertura em `src/test/java`.
- Mantenha regras de negócio na camada apropriada; evite duplicá-las em recursos REST.
- Preserve as migrações já aplicadas. Mudanças de esquema devem ser feitas em uma nova migração Flyway, sem editar migrações antigas.
- Use quatro espaços de indentação em Java e siga o estilo existente nos demais arquivos.
- Não introduza serviços, bibliotecas ou mudanças de infraestrutura fora do escopo.

## Critério de conclusão

Informe o que mudou, os testes e verificações realmente executados com seus resultados, e limitações ou decisões relevantes. Não declare uma validação como aprovada se o comando correspondente não foi executado com sucesso.
