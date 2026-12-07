---
name: arquitetura-cloud-infra
description: Desenhe ou implemente arquitetura cloud e infraestrutura como código para este backend. Use em pedidos de topologia, rede, deploy, Kubernetes/ECS, cloud, Terraform ou operação de infraestrutura.
---

# Arquitetura cloud e infraestrutura

1. Inspecione o `AGENTS.md`, README, Dockerfile, Compose, configurações e infraestrutura já existentes. Separe claramente o que está implementado do que é apenas uma recomendação.
2. Preserve o provedor e as ferramentas de IaC já escolhidas pelo projeto. Se não houver provedor definido e o pedido exigir arquivos executáveis específicos de uma nuvem, não invente a escolha: proponha as opções adequadas e peça a decisão. Para um pedido apenas de arquitetura, apresente uma visão neutra ou assinale as opções assumidas.
3. Modele a solução em torno do backend atual (API Quarkus, Kafka e PostgreSQL), considerando ambientes, entrada e balanceamento, rede privada, identidade e segredos, persistência, observabilidade, escalabilidade, backups/recuperação e custo operacional conforme o escopo.
4. Quando criar ou alterar IaC, siga os padrões existentes e mantenha módulos, variáveis, outputs e ambientes claros. Não adicione credenciais, valores secretos ou identificadores reais de contas. Documente premissas, dependências e passos de validação.
5. Valide estaticamente os arquivos com as ferramentas presentes no repositório. Para Terraform, use `terraform fmt -check`; quando a inicialização e os providers estiverem disponíveis, execute também `terraform validate` e `terraform plan`. Se faltarem rede, providers ou credenciais, informe isso sem alegar validação concluída.
6. Não execute `apply`, `destroy`, publicação, alteração em conta cloud ou outro comando que crie, altere ou remova recursos reais sem autorização explícita para aquela ação e ambiente. Um plano de Terraform é evidência para revisão; não é autorização para aplicá-lo.
7. Atualize diagramas e documentação de arquitetura quando isso fizer parte do pedido. Identifique explicitamente recursos existentes, mudanças propostas e componentes ainda não provisionados.
8. Na entrega, resuma arquivos, topologia e decisões, comandos de validação com resultados e quaisquer riscos, custos ou lacunas relevantes.
