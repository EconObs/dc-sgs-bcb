[EN](./README.md) | [PT](./README.pt.md)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

# EconObs SGS BCB

**Coletor Minimalista de Dados SGS do BCB**

Um coletor Python local-first para recuperar e preservar séries temporais econômicas publicadas pelo Banco Central do Brasil (BCB).

Parte do **EconObs — Financial Intelligence & Economic Observation**, uma iniciativa independente de pesquisa voltada à coleta automatizada de dados econômicos e à observação reprodutível.

## Funcionalidades

- Recupera séries temporais econômicas históricas do BCB.
- Utiliza a API oficial do BCB SGS.
- Permite a coleta por identificador de série SGS.
- Preserva as respostas originais da API como snapshots JSON.
- Gera arquivos de coleta identificados por timestamp.
- Inclui testes automatizados utilizando o framework `unittest` da biblioteca padrão do Python.
- Não requer dependências Python de terceiros.

## Requisitos

- Python 3.9 ou superior.
- Conectividade com a internet (para coleta de dados).
- Nenhuma dependência Python de terceiros.

## Utilização

Para coletar uma série SGS:

```bash
PYTHONPATH=src python3 -m econobs_sgs.collector \
    --series-id 433 \
    --start 2026-12-01 \
    --end 2026-12-18
```

O argumento `--series-id` identifica o indicador econômico na base de dados SGS do BCB.

O identificador padrão da série é `26637`.

As datas devem utilizar o formato `YYYY-MM-DD`.

### Argumentos da linha de comando

| Argumento     | Obrigatório | Descrição                                    |
| ------------- | ----------- | -------------------------------------------- |
| `--series-id` | Não         | Identificador da série SGS (padrão: `26637`) |
| `--start`     | Sim         | Data inicial (`YYYY-MM-DD`)                  |
| `--end`       | Sim         | Data final (`YYYY-MM-DD`)                    |

## Testes automatizados

O projeto inclui uma suíte de testes automatizados baseada no framework `unittest`, integrado à biblioteca padrão do Python.

Os testes são executados localmente, sem realizar requisições HTTP à API do BCB e sem exigir conectividade com a internet.

### Executar todos os testes

A partir do diretório raiz do projeto:

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

A opção `-v` habilita a saída detalhada (*verbose*), exibindo individualmente os casos de teste e seus respectivos resultados.

### Executar os testes sem saída detalhada

```bash
PYTHONPATH=src python3 -m unittest discover -s tests
```

### Executar um módulo específico de testes

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -p 'test_collector.py' -v
```

### Escopo dos testes

A suíte atual verifica:

- Construção de URLs e formatação dos parâmetros de consulta.
- Validação dos identificadores de série e intervalos de datas.
- Geração dos nomes dos arquivos de snapshot.
- Persistência dos dados brutos e proteção contra sobrescrita.
- Configuração das requisições HTTP e tratamento das respostas.
- Erros HTTP e falhas de comunicação.
- Preservação de respostas inválidas e vazias.
- Orquestração do processo de coleta.

Os testes utilizam `unittest.mock` para isolar operações externas e diretórios temporários para evitar modificações no armazenamento de dados do projeto.

## Saída

Os snapshots JSON brutos são armazenados em:

```text
data/raw/
```

Cada coleta gera um arquivo individual identificado pelo código da série SGS, período solicitado e timestamp de coleta em UTC.

Snapshots existentes não são sobrescritos.

## Fonte dos dados

[BCB SGS API — Serviço Oficial de Dados](https://api.bcb.gov.br/dados/serie/)

## \:microscope: Pesquisa

Consulte [RESEARCH.md](RESEARCH.md) para conhecer o contexto da pesquisa, metodologia, arquitetura, contrato de dados e roteiro de desenvolvimento.

## \:balance_scale: Licença

Código: Apache 2.0
Documentação: CC BY 4.0

\<br />

---

**EconObs — Financial Intelligence & Economic Observation**

\<div align="center">   \<a href="[https://github.com/EconObs](https://github.com/EconObs)">\<img alt="Static Badge" src="[https://img.shields.io/badge/-GitHub?style=social&logo=github&logoSize=auto&label=EconObs&link=https%3A%2F%2Fgithub.com%2FEconObs](https://img.shields.io/badge/-GitHub?style=social\&logo=github\&logoSize=auto\&label=EconObs\&link=https%3A%2F%2Fgithub.com%2FEconObs)">\</a>   \<a href="[https://gitlab.com/EconObs](https://gitlab.com/EconObs)">\<img alt="Static Badge" src="[https://img.shields.io/badge/-GitLab?style=social&logo=gitlab&logoSize=auto&label=EconObs&link=https%3A%2F%2Fgitlab.com%2FEconObs](https://img.shields.io/badge/-GitLab?style=social\&logo=gitlab\&logoSize=auto\&label=EconObs\&link=https%3A%2F%2Fgitlab.com%2FEconObs)">\</a> \</div>
