<img width="2172" height="724" alt="logo-days-cloud png" src="https://github.com/user-attachments/assets/302fd713-2bfe-43ad-8447-199b645462c0" />

# Days Cloud | Data Lake Serverless na AWS

Trabalho de Conclusão de Curso da Escola da Nuvem, 2026. No Case 2, a equipe Days Cloud projetou uma arquitetura para organizar PDFs e imagens da Startup XYZ, um SaaS de extração de dados com IA. O data lake preserva os documentos originais e seus metadados para futuros usos autorizados em treinamento e avaliação de modelos.

| Requisito | Proposta |
| --- | --- |
| Ingerir 50 mil documentos por mês | Transferência direta ao Amazon S3 privado e validação assíncrona com EventBridge, SQS e Lambda. |
| Dar acesso por 365 dias | Autenticação com Cognito e autorização por proprietário, estado e prazo antes de gerar uma URL pré-assinada. |
| Preservar o histórico | S3 Lifecycle transfere o acervo ao Glacier Deep Archive após 365 dias, sem expiração automática. |
| Crescer com custo previsível | Projeção de 600 mil documentos em 1 ano, 1,8 milhão em 3 anos e 3 milhões em 5 anos. |

## Arquitetura

![Visão geral da arquitetura AWS da Days Cloud](docs/diagrama-aws.jpeg)

A base usa serviços gerenciados Multi-AZ em `us-east-1`. A evolução prevê contingência Pilot Light em `us-west-2`, com a recuperação de identidade e a classe da réplica ainda em avaliação. O relatório consolida o desenho, as estimativas e o plano de validação.

## FinOps

No mês 60, o modelo do Amazon S3 projeta **US$ 19,04/mês** com Lifecycle, ante **US$ 67,63/mês** com todo o acervo no S3 Standard. A diferença de **US$ 48,59/mês (71,8%)** considera arquivos de 1 MiB, na região `us-east-1`, sem downloads nem réplica regional.

## Documentação

| Material | Conteúdo |
| --- | --- |
| [Arquitetura e validação](docs/arquitetura.md) | Jornadas, controles técnicos, continuidade e critérios de aceitação. |
| [Modelagem FinOps](docs/finops.md) | Premissas, custos acumulados, fórmula e opções para recuperação regional. |
| [Relatório PDCA](docs/relatorio-pdca.pdf) | Documento consolidado de 10 de dezembro de 2026. |
| [Apresentação do TCC](docs/apresentacao.pdf) | Síntese da solução, decisões e estimativas da equipe. |

## Equipe

A equipe aplicou o ciclo PDCA aos seis pilares do AWS Well-Architected Framework.

| Integrante | Pilar |
| --- | --- |
| Carlos | Segurança |
| Bruna | Confiabilidade |
| Silas | Excelência Operacional |
| Samuel | Eficiência de Desempenho |
| Kauã Silva | Otimização de Custos e FinOps |
| Gabriele | Sustentabilidade |
