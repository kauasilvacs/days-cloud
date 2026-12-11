# Modelagem FinOps

[Voltar ao projeto](../README.md) · [Consultar o relatório PDCA](relatorio-pdca.pdf)

O cenário principal acompanha 50 mil novos objetos por mês em `us-east-1`, com 365 dias em S3 Standard e transição para S3 Glacier Deep Archive sem expiração do acervo. Inclui armazenamento, metadados de arquivo, uma operação PUT por envio e transições do Lifecycle. Downloads, replicação regional, restaurações, processamento de IA e demais serviços entram em estimativas próprias.

## Custos acumulados do Amazon S3

| Horizonte | Volume de documentos | Média de 1 MiB | Média de 5 MiB |
| --- | ---: | ---: | ---: |
| 1 ano | 600 mil | US$ 90,60 | US$ 440,99 |
| 2 anos | 1,2 milhão | US$ 289,89 | US$ 1.302,24 |
| 3 anos | 1,8 milhão | US$ 497,62 | US$ 2.199,77 |
| 5 anos | 3 milhões | US$ 938,41 | US$ 4.103,70 |

No mês 60, para arquivos de 1 MiB, a diferença entre tudo em Standard (US$ 67,63/mês) e o Lifecycle (US$ 19,04/mês) é de US$ 48,59/mês. São 600 mil documentos ativos e 2,4 milhões arquivados nesse ponto do modelo.

## Como reproduzir a projeção

Para cada mês, some a camada Standard (objetos ativos e 8 KiB de metadados por objeto frio), o Glacier Deep Archive (conteúdo frio e 32 KiB de metadados por objeto frio), os PUTs e as transições após o mês 12. O relatório usa US$ 0,023 por GiB-mês em Standard, US$ 0,00099 por GiB-mês em Deep Archive, US$ 0,005 por mil PUTs e US$ 0,05 por mil transições. Os volumes de cada camada são calculados por coorte mensal.

## Critérios de decisão

- A escolha entre espelho regional, réplica fria ou operação em uma região depende do custo incremental e do tempo de retomada que o negócio aceita.
- O AWS Budgets apoia o acompanhamento do gasto real e previsto. A aprovação do orçamento considera os serviços da aplicação, o tráfego, as restaurações e os custos dos lotes de IA.
- Custo por documento, por cliente e por lote restaurado são indicadores propostos para um futuro piloto.

[Preços de referência do Amazon S3](https://aws.amazon.com/s3/pricing/) · [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
