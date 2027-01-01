# Pesquisa — EconObs SGS BCB

## 1. Contexto

O EconObs SGS BCB é um projeto experimental de pesquisa integrado ao **EconObs — Financial Intelligence & Economic Observation**.

O projeto investiga a engenharia de sistemas automatizados para coleta, preservação e processamento de indicadores econômicos e financeiros provenientes de fontes públicas de dados.

As séries temporais econômicas são instrumentos fundamentais para a observação macroeconômica. Sua coleta sistemática oferece uma base prática para estudar aquisição de dados, consistência histórica, rastreabilidade das fontes e reprodutibilidade da observação.

O Banco Central do Brasil (BCB) disponibiliza séries históricas econômicas e financeiras por meio de seu Sistema Gerenciador de Séries Temporais (SGS), tornando-o uma fonte adequada para uma implementação inicial de pesquisa local.

## 2. Objetivo da Pesquisa

O objetivo principal é estabelecer um processo mínimo e reproduzível para coletar séries temporais econômicas por meio da API do SGS do BCB.

A questão inicial da pesquisa é:

**Como dados econômicos publicamente disponíveis podem ser coletados e preservados de maneira transparente, rastreável e reproduzível, utilizando uma arquitetura mínima de software?**

O projeto concentra-se inicialmente em:

- Aquisição automatizada de dados.
- Preservação das respostas originais das fontes.
- Identificação dos eventos de coleta.
- Separação entre dados brutos e dados processados.
- Fundamentos para validação e padronização posterior dos dados.

## 3. Escopo do MVP Inicial

A primeira implementação limita deliberadamente suas responsabilidades a duas operações:

1. Recuperar séries temporais econômicas da API do SGS do BCB.
2. Persistir a resposta HTTP original como um snapshot JSON local.

As séries são identificadas por seus respectivos códigos numéricos do SGS.

A implementação inicial não realiza normalização, deduplicação, agregação ou processamento analítico.

Essa restrição é intencional: o primeiro objetivo é estabelecer um mecanismo confiável de aquisição e preservação antes de introduzir complexidades adicionais de processamento.

## 4. Fonte de Dados

**Provedor:** Banco Central do Brasil (BCB)

**Serviço:** Sistema Gerenciador de Séries Temporais (SGS)

**API:** API do SGS do BCB

**Padrão do endpoint:**

`/dados/serie/bcdata.sgs.{series_code}/dados`

Endpoint oficial da API:

https://api.bcb.gov.br/dados/serie/

O endpoint recebe um identificador numérico de série e um intervalo de datas, retornando as observações históricas correspondentes no formato JSON.

Os campos relevantes incluem:

| Campo | Descrição |
|---|---|
| `data` | Data da observação |
| `valor` | Valor observado da série |

A resposta completa da API é preservada conforme recebida, incluindo os registros originais das observações.

## 5. Metodologia de Coleta

O processo de coleta segue quatro etapas distintas.

### 5.1 Construção da requisição

O coletor constrói a requisição à API utilizando:

- Identificador da série SGS.
- Data inicial.
- Data final.
- Formato de resposta JSON.

### 5.2 Aquisição dos dados

Uma requisição HTTP GET recupera a resposta do serviço SGS do BCB.

A implementação utiliza a biblioteca padrão do Python e um tempo limite configurável para a requisição.

### 5.3 Identificação do snapshot

Cada coleta recebe um nome de arquivo contendo:

- Identificador da série SGS.
- Intervalo de datas solicitado.
- Timestamp da coleta em UTC.

Isso permite que múltiplos eventos de coleta para o mesmo período histórico coexistam sem sobrescrever snapshots anteriores.

### 5.4 Persistência dos dados brutos

A resposta é gravada diretamente no sistema de arquivos local como um snapshot JSON.

O coletor preserva os bytes originais da resposta, em vez de interpretar e serializar novamente o conteúdo recebido.

Essa abordagem evita modificações desnecessárias na representação fornecida pela fonte.

## 6. Arquitetura

A implementação inicial segue uma arquitetura deliberadamente minimalista.

```text
                 API SGS do BCB
                       |
                       v
                   build_url()
                       |
                       v
                   fetch_raw()
                       |
                       v
                 build_filename()
                       |
                       v
                   save_raw()
                       |
                       v
                   data/raw/
                  arquivos JSON
```

A implementação separa operações determinísticas de efeitos colaterais externos.

| Função | Responsabilidade | Pura |
|---|---|---|
| `build_url()` | Construir a URL da API | Sim |
| `fetch_raw()` | Recuperar a resposta HTTP | Não |
| `build_filename()` | Gerar o nome do snapshot | Sim |
| `save_raw()` | Persistir os bytes da resposta | Não |
| `collect()` | Coordenar o processo de coleta | Não |

Essa separação facilita testes independentes e futuras extensões.

### 6.1 Estrutura do Projeto

```text
econobs-sgs-bcb/
├── src/
│   └── econobs_sgs/
│       ├── __init__.py
│       └── collector.py
├── data/
│   └── raw/
├── README.md
├── README.pt.md
├── RESEARCH.md
├── RESEARCH.pt.md
├── requirements.txt
└── .gitignore
```

## 7. Preservação dos Dados Brutos

A camada raw é o primeiro estágio da arquitetura de dados proposta.

Sua principal responsabilidade é preservar as informações da fonte antes de qualquer transformação.

Armazenamento inicial:

```text
data/
└── raw/
    ├── sgs_433_*.json
    ├── sgs_26637_*.json
    └── ...
```

Os snapshots são tratados como artefatos imutáveis de coleta.

O coletor utiliza a criação exclusiva de arquivos para evitar sobrescritas acidentais.

Versões futuras poderão introduzir metadados adicionais, hashes de integridade e manifestos de coleta.

## 8. Contrato de Dados Compartilhado

O ecossistema EconObs, em seu conjunto, requer interfaces padronizadas entre projetos independentes.

O artefato compartilhado proposto é:

`econobs-indicators-schema`

Cada série do SGS representa um indicador econômico individual, identificado pelo código da série no BCB.

Um identificador padronizado futuro para os indicadores poderá seguir o padrão:

`macro_sgs_{series_code}`

Espera-se que a futura camada Silver exponha um conjunto de dados padronizado contendo:

- `data`
- `valor`
- `series_code`
- `source_snapshot`
- `ingested_at`

O contrato definirá os tipos dos campos, atributos obrigatórios, semântica das datas de observação, representação numérica e regras de versionamento.

O coletor EconObs será responsável pela aquisição e preservação das observações da fonte. Projetos consumidores poderão utilizar indicadores padronizados sem modificar o conjunto de dados original.

O contrato é uma integração planejada e ainda não está implementado no MVP inicial.

## 9. Restrições e Limitações Técnicas

A implementação inicial apresenta as seguintes limitações:

- Não possui agendamento automático.
- Não possui mecanismo de novas tentativas ou backoff.
- Não possui divisão automática de intervalos de datas.
- Não realiza normalização dos dados.
- Não realiza deduplicação.
- Não realiza validação de integridade.
- Não possui integração com banco de dados.
- Não implementa camadas Bronze ou Silver.
- Não realiza correlação automatizada entre fontes.

Consultas históricas devem ser tratadas com cautela até que a completude das respostas e os limites das coletas sejam validados.

A semântica das datas de observação e dos valores numéricos retornados pelo BCB também deverá ser verificada antes da definição de representações padronizadas na camada Silver.

## 10. Roteiro de Desenvolvimento

| Versão | Objetivo de Pesquisa e Engenharia |
|---|---|
| 0.1 | Coleta da API e persistência JSON dos dados brutos |
| 0.2 | Camada Bronze e validação estrutural |
| 0.3 | Camada Silver e contrato de dados compartilhado |
| 0.4 | Testes de integridade, consistência e reprodutibilidade |
| 0.5 | Notebooks exploratórios e análise de indicadores |
| 0.6 | Integração de fontes adicionais de dados macrofinanceiros |

Cada etapa deverá introduzir novas capacidades sem comprometer a preservação dos dados brutos coletados anteriormente.

## 11. Princípios de Pesquisa

O projeto segue os seguintes princípios:

- **Reprodutibilidade:** Os procedimentos de coleta devem ser documentados e passíveis de repetição.
- **Rastreabilidade:** Os indicadores processados devem permanecer rastreáveis até seus snapshots originais.
- **Transparência:** As transformações de dados e as premissas adotadas devem ser explícitas.
- **Minimalismo:** A complexidade arquitetural deve ser introduzida somente quando justificada.
- **Resiliência:** À medida que o projeto amadurecer, os sistemas de coleta deverão considerar mudanças e indisponibilidades das APIs externas.
- **Interoperabilidade:** Indicadores padronizados devem poder ser consumidos por projetos independentes de pesquisa e software.

## 12. Resultado Esperado

O resultado inicial esperado é um coletor de dados pequeno, funcional e reproduzível.

Além do próprio software, o projeto estabelece os fundamentos para estudar pipelines automatizados de observação econômica e a relação entre evidências brutas das fontes, indicadores padronizados e resultados analíticos.

---

**EconObs — Financial Intelligence & Economic Observation**

<div align="center">
  <a href="https://github.com/EconObs"><img alt="Static Badge" src="https://img.shields.io/badge/-GitHub?style=social&logo=github&logoSize=auto&label=EconObs&link=https%3A%2F%2Fgithub.com%2FEconObs"></a>
  <a href="https://gitlab.com/EconObs"><img alt="Static Badge" src="https://img.shields.io/badge/-GitLab?style=social&logo=gitlab&logoSize=auto&label=EconObs&link=https%3A%2F%2Fgitlab.com%2FEconObs"></a>
</div>
