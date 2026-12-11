# Arquitetura e validação

[Voltar ao projeto](../README.md) · [Abrir o diagrama](diagrama-aws.jpeg) · [Consultar o relatório PDCA](relatorio-pdca.pdf)

## Do upload ao arquivamento

1. O cliente faz login no Amazon Cognito e recebe um JWT. O AWS WAF protege o Amazon API Gateway REST. A função Lambda de controle confere a identidade e registra o documento como `PENDENTE` no DynamoDB.
2. O cliente usa uma URL pré-assinada de curta duração para enviar o arquivo ao S3 privado. O backend constrói a chave do objeto usando os identificadores autorizados.
3. O evento de criação do objeto passa por EventBridge e SQS. Uma função Lambda confere formato, tamanho e integridade e altera o estado para `DISPONÍVEL` ou `REJEITADO`. Gravações condicionais no catálogo tornam a atualização idempotente. Uma DLQ recebe falhas técnicas persistentes.
4. Na consulta, o backend verifica proprietário, estado e prazo antes de gerar uma URL de download temporária. Aos 365 dias, a aplicação informa `ACESSO_ENCERRADO` e o S3 Lifecycle move o objeto ao Glacier Deep Archive. Processos internos autorizados podem restaurar lotes selecionados para futuros usos em IA.

## Controles previstos

| Área | Decisão de arquitetura |
| --- | --- |
| Identidade e armazenamento | IAM de menor privilégio, TLS, SSE-S3, S3 Block Public Access e versionamento. Object Lock em modo Governance por 7 anos está em avaliação. |
| Operação | CloudWatch para métricas, logs e alarmes, SNS para notificações e CloudTrail para auditoria. OpenTelemetry e X-Ray apoiam o rastreamento distribuído. |
| Continuidade | Base Multi-AZ em `us-east-1`. Pilot Light em `us-west-2` é evolução proposta, com S3 CRR, DynamoDB Global Tables, CloudFormation e Route 53. A classe da réplica e a recuperação do Cognito ainda precisam de decisão e validação. |
| Restauração | Selecionar os lotes por autorização e finalidade antes de restaurar. Step Functions pode orquestrar a restauração no futuro. |
| Custos | AWS Budgets para acompanhamento do gasto real e previsto. As metas de orçamento dependem de aprovação do negócio. |

## Ciclo PDCA

- **Plan** · Levantamos volume, requisitos de negócio, janela de acesso e responsabilidades.
- **Do** · Desenhamos a ingestão, o catálogo, o isolamento entre clientes, a observabilidade e a retenção.
- **Check** · Comparamos cenários de custo e definimos critérios de aceitação.
- **Act** · Consolidamos as decisões e definimos pendências de retenção, continuidade e governança de dados para IA.

## Critérios de aceitação planejados

| Cenário | Resultado esperado |
| --- | --- |
| Acesso com outro usuário, token inválido ou URL expirada | Solicitação negada e nenhum acesso indevido ao documento. |
| Eventos duplicados e falhas na validação | Estado consistente no catálogo, encaminhamento à DLQ após as tentativas e reprocessamento controlado. |
| Fim da janela de acesso | Acesso externo encerrado, transição de armazenamento verificada e restauração interna restrita aos lotes autorizados. |
| Variação de carga | Medir latências p95/p99, erros, idade da fila e tempo entre upload e disponibilidade. |
| Falha regional | Validar login, catálogo e recuperação de documentos recentes. Metas propostas de RPO de até 15 minutos e RTO de até 2 horas. |

Os critérios descrevem a validação planejada para uma futura implantação. O TCC entrega a proposta conceitual e a documentação.
