# Pesquisa — Aquisição de Dados na EconObs

**Versão do documento:** 0.1  
**Área de pesquisa:** Data Acquisition  
**Organização:** EconObs — Financial Intelligence & Economic Observation

## 1. Contexto

A EconObs é uma iniciativa independente de pesquisa dedicada à inteligência financeira e à observação econômica por meio da aquisição, preservação e análise sistemáticas de dados provenientes de fontes públicas e proprietárias.

A aquisição de dados é uma atividade fundamental nesse ecossistema de pesquisa. A confiabilidade das etapas posteriores de observação e análise depende da capacidade de identificar as fontes, compreender suas interfaces, capturar seus resultados e preservar evidências suficientes sobre como os dados foram obtidos.

Esta área de pesquisa investiga a engenharia de sistemas de software pequenos e executáveis de forma independente para adquirir dados de instituições e serviços externos. Os sistemas são desenvolvidos como projetos distintos, de modo que o comportamento específico das fontes, as restrições técnicas e as decisões operacionais permaneçam explícitos.

## 2. Objetivos da pesquisa

O objetivo geral é desenvolver métodos reproduzíveis e práticas de software para adquirir e preservar dados provenientes de fontes externas.

A questão inicial de pesquisa é:

**Como adquirir e preservar dados publicados por instituições e serviços independentes de maneira transparente, rastreável e reproduzível, utilizando sistemas de software manuteníveis?**

A pesquisa aborda inicialmente:

- Acesso a fontes externas por meio de interfaces documentadas.
- Construção e execução confiáveis de requisições de aquisição.
- Captura e preservação de respostas ou artefatos das fontes.
- Identificação e documentação dos eventos de coleta.
- Separação entre aquisição bruta e processamento posterior.
- Observação da disponibilidade, do comportamento e das limitações técnicas das fontes.
- Desenvolvimento de práticas de engenharia de software que favoreçam a manutenção de longo prazo.

## 3. Escopo e limites

O escopo inicial é deliberadamente limitado à aquisição e à preservação de dados.

Espera-se que um sistema mínimo de aquisição estabeleça as seguintes capacidades:

1. Definir a fonte e o recurso solicitado.
2. Construir uma requisição utilizando parâmetros explícitos.
3. Executar a requisição e capturar a resposta ou o artefato da fonte.
4. Registrar o resultado e o contexto necessário para identificar o evento de coleta.
5. Persistir o artefato capturado em local e formato documentados.

A etapa de aquisição não inclui, por padrão:

- Normalização ou transformação semântica.
- Deduplicação ou agregação.
- Processamento estatístico ou analítico.
- Correlação entre fontes independentes.
- Construção de um conjunto de dados analítico compartilhado.
- Agendamento automatizado ou orquestração entre projetos do ecossistema.

Essas atividades poderão ser desenvolvidas em etapas posteriores da pesquisa ou em projetos separados. Sua existência não deve ser presumida apenas por fazerem parte da direção mais ampla da pesquisa EconObs.

## 4. Fontes de dados e interfaces externas

Cada projeto de aquisição é responsável por documentar a fonte externa à qual tem acesso.

Essa documentação deve identificar, quando aplicável:

- A instituição ou o serviço que publica os dados.
- A interface oficial, API, protocolo ou mecanismo de acesso.
- O recurso ou conjunto de dados solicitado.
- Os parâmetros necessários para construir uma requisição.
- O formato da resposta e sua estrutura documentada.
- Requisitos de autenticação e restrições de acesso.
- Termos de uso, limites de requisição e restrições operacionais relevantes.
- A documentação técnica oficial.

O comportamento da fonte deve ser estabelecido por documentação e observação. Campos, convenções de timestamp, paginação, comportamento de revisões históricas, garantias de completude e outras características da interface não devem ser presumidos sem verificação.

## 5. Metodologia de aquisição

O processo de aquisição é organizado em algumas etapas conceituais. Sua implementação concreta pode variar conforme a fonte e o projeto de software.

### 5.1 Identificação da fonte

Identificar a fonte, o recurso de dados, o mecanismo oficial de acesso e a documentação necessária para compreender a interface.

Registrar as restrições relevantes e distinguir garantias documentadas de comportamentos observados.

### 5.2 Construção da requisição

Construir requisições a partir de parâmetros explícitos. Os parâmetros devem ser compreensíveis, validados quando apropriado e documentados em relação à interface da fonte.

A requisição deve permitir identificar qual recurso foi solicitado e quais critérios de seleção foram aplicados.

### 5.3 Aquisição dos dados

Executar a requisição e capturar a resposta ou o artefato disponibilizado pela fonte.

A implementação deve documentar os comportamentos relevantes, incluindo:

- Protocolo de transporte ou mecanismo de acesso.
- Formato da resposta ou do artefato.
- Comportamento de timeout e conexão.
- Tratamento de erros.
- Comportamento de novas tentativas, quando implementado.
- Paginação ou divisão de janelas de consulta, quando aplicável.

Uma funcionalidade não implementada não deve ser descrita como uma capacidade existente.

### 5.4 Identificação da coleta

Um evento de coleta deve ser identificável independentemente dos valores de dados que retorna.

Seu contexto pode incluir fonte, recurso solicitado, parâmetros, período solicitado, timestamp de execução e fuso horário, status da resposta, resultado da aquisição e versão do software.

O período solicitado não deve ser confundido com o período efetivamente representado na resposta.

### 5.5 Persistência dos artefatos brutos

O artefato capturado deve ser persistido em local e formato documentados.

A documentação deve distinguir entre preservar os bytes originais da resposta, armazenar uma representação decodificada e serializar os dados após o processamento de parsing. Essas operações não são equivalentes e podem ter implicações diferentes para a fidelidade à fonte.

Os artefatos brutos devem permanecer distinguíveis dos dados que tenham sido normalizados, validados, enriquecidos, agregados ou transformados de outra maneira.

## 6. Arquitetura conceitual

O fluxo conceitual comum é:

```text
             FONTE EXTERNA DE DADOS
                       |
                       v
               Identificação da fonte
                       |
                       v
              Construção da requisição
                       |
                       v
                  Aquisição dos dados
                       |
                       v
               Identificação da coleta
                       |
                       v
             Persistência do artefato bruto
                       |
                       v
                 Evidência preservada
```

Esse diagrama descreve responsabilidades, não nomes obrigatórios de funções, linguagens de programação, frameworks ou estruturas de repositório.

### 6.1 Separação de responsabilidades

| Responsabilidade | Finalidade |
|---|---|
| Identificação da fonte | Estabelece qual fonte e recurso serão acessados. |
| Construção da requisição | Monta uma requisição a partir de parâmetros explícitos. |
| Aquisição dos dados | Comunica-se com a fonte externa e captura sua resposta. |
| Identificação da coleta | Registra o contexto e o resultado do evento de coleta. |
| Persistência bruta | Armazena o artefato capturado de forma documentada. |
| Orquestração | Coordena o processo de aquisição. |

A separação favorece testes, revisão e extensões futuras sem exigir que todos os projetos utilizem uma implementação interna idêntica.

## 7. Preservação dos dados brutos

A preservação bruta é uma preocupação fundamental da pesquisa de aquisição da EconObs.

O objetivo dessa etapa é reter evidências da fonte antes que o processamento posterior altere sua representação ou significado.

Cada projeto deve documentar:

- Onde os artefatos capturados são armazenados.
- Qual representação é persistida.
- Como os artefatos são nomeados e organizados.
- Se eventos de coleta repetidos geram artefatos distintos.
- Se a sobrescrita é possível e sob qual política explícita.
- Como aquisições incompletas e malsucedidas são representadas.
- Se metadados da resposta, hashes de integridade ou manifestos são produzidos.

Um artefato existente não deve ser substituído silenciosamente. Qualquer comportamento de sobrescrita, substituição ou deduplicação deve ser explícito, documentado e justificado.

O termo *raw* deve ser utilizado com cuidado. Uma resposta processada por parsing e serializada em um novo arquivo pode ser uma representação capturada útil, mas não é necessariamente idêntica, byte a byte, à resposta HTTP original.

## 8. Contratos compartilhados e interoperabilidade

A interoperabilidade é um objetivo de longo prazo do ecossistema EconObs. Projetos independentes de aquisição poderão futuramente fornecer dados a componentes comuns de processamento, armazenamento e análise.

Entretanto, um contrato de dados compartilhado não é um pré-requisito para a etapa inicial de aquisição.

Antes da adoção de um contrato compartilhado, seu escopo e sua semântica devem ser definidos. Isso inclui nomes e tipos de campos, atributos obrigatórios e opcionais, unidades, convenções de timestamp, proveniência, versionamento de schema, compatibilidade e relação entre registros padronizados e seus artefatos de origem.

Um projeto não deve declarar que implementa um contrato compartilhado ou uma saída padronizada sem que esse comportamento tenha sido especificado, implementado e testado.

A distinção entre artefatos da fonte e representações downstream deve permanecer explícita.

## 9. Governança de software

A governança de software é um objetivo transversal da pesquisa. Ela se aplica ao desenvolvimento e à manutenção dos sistemas de aquisição, e não apenas às suas funções de manipulação de dados.

### 9.1 Controle de versão e histórico de mudanças

Código-fonte e documentação devem ser mantidos sob controle de versão.

O histórico deve permitir compreender a evolução do projeto. As mudanças devem ser suficientemente pequenas para permitir revisão e devem comunicar sua finalidade.

As mensagens de commit devem descrever a mudança efetivamente realizada e seguir uma convenção consistente. Quando Conventional Commits for adotado, seus tipos e escopos devem ser utilizados de maneira coerente, sem representar incorretamente o trabalho realizado.

Branches e pull requests podem ser utilizados conforme o porte do projeto e o modelo de contribuição. O processo deve preservar a possibilidade de revisão e um histórico claro de integração.

### 9.2 Versionamento e releases

Os projetos devem utilizar versões explícitas de software e documentar mudanças relevantes.

Semantic Versioning oferece um modelo comum para comunicar alterações de compatibilidade:

- **MAJOR:** mudanças incompatíveis em uma interface publicada.
- **MINOR:** novas funcionalidades compatíveis com versões anteriores.
- **PATCH:** correções compatíveis com versões anteriores.

O versionamento deve refletir a maturidade e as interfaces reais de cada projeto. Um número de versão não deve sugerir estabilidade ou compatibilidade que ainda não tenham sido estabelecidas.

### 9.3 Documentação

A documentação faz parte do software, não é uma descrição opcional acrescentada após a implementação.

No mínimo, um projeto deve explicar sua finalidade, escopo, requisitos, procedimento de execução, saídas esperadas, fonte de dados, limitações e contexto de pesquisa.

A documentação deve distinguir o comportamento implementado do trabalho planejado. Exemplos e comandos devem ser conferidos em relação à implementação real.

Quando forem mantidas versões em inglês e português brasileiro, ambas devem comunicar significado técnico equivalente.

### 9.4 Licenciamento e atribuição

Cada projeto deve explicitar seus termos de licenciamento.

Código e documentação podem utilizar licenças diferentes. Dependências e materiais externos devem preservar seus avisos e requisitos de atribuição aplicáveis.

### 9.5 Dependências e ambientes reproduzíveis

As dependências devem ser explícitas e limitadas ao que o projeto necessita.

O projeto deve documentar os requisitos de execução e oferecer um procedimento de instalação reproduzível, adequado à sua tecnologia. Atualizações de dependências devem ser revisadas como mudanças que podem afetar comportamento, segurança ou reprodutibilidade.

### 9.6 Segurança

Os projetos devem evitar o versionamento de credenciais, tokens de acesso, chaves privadas ou outros segredos.

Configurações que variam conforme o ambiente devem ser tratadas separadamente do código-fonte. Relatos de segurança e tratamento de vulnerabilidades devem seguir as práticas de segurança documentadas pela organização.

Interfaces externas devem ser tratadas como dependências sujeitas a falhas, mudanças ou indisponibilidade. O tratamento de erros e as premissas operacionais devem ser documentados.

### 9.7 Testes e revisão

Os testes devem evoluir de acordo com a complexidade e os riscos do sistema.

Na etapa inicial, testes e verificações manuais devem estabelecer que as requisições são construídas corretamente, que falhas são apresentadas de maneira visível e que os artefatos capturados são gravados no local esperado. Etapas posteriores poderão introduzir verificações estruturais, de integridade, regressão e reprodutibilidade.

A revisão deve considerar correção, clareza, segurança, documentação e consistência com o escopo declarado do projeto.

## 10. Desenvolvimento humano e aprendizagem progressiva

O ecossistema de pesquisa também tem como objetivo apoiar uma evolução gradual do conhecimento e das práticas de engenharia.

A progressão deve ocorrer por meio de etapas concretas e compreensíveis. Cada etapa introduz um conjunto limitado de novos conceitos, reutilizando e consolidando competências adquiridas anteriormente.

Uma progressão de aprendizagem sugerida é:

| Etapa | Foco de engenharia | Resultado de aprendizagem |
|---|---|---|
| 1. Compreender a fonte | Ler a documentação e identificar recursos e restrições. | Explicar de onde vêm os dados e como podem ser acessados. |
| 2. Fazer uma requisição | Construir e executar uma requisição básica. | Compreender parâmetros, respostas e fundamentos de HTTP. |
| 3. Capturar a resposta | Persistir o artefato adquirido. | Distinguir aquisição de processamento e compreender representações de dados. |
| 4. Tratar falhas | Lidar com timeouts, respostas malsucedidas e entradas inválidas. | Construir comportamentos previsíveis diante de dependências externas. |
| 5. Identificar eventos de coleta | Registrar o contexto e o resultado de cada execução. | Melhorar rastreabilidade e reprodutibilidade. |
| 6. Governar o código | Aplicar controle de versão, documentação, licenciamento e revisão. | Produzir software que outras pessoas possam compreender e manter. |
| 7. Verificar o comportamento | Introduzir testes e verificações de integridade adequados à implementação. | Desenvolver confiança no processo de aquisição e em suas saídas. |
| 8. Evoluir com responsabilidade | Adicionar agendamento, padronização, integração ou análise quando justificado. | Compreender limites arquiteturais e consequências da complexidade adicional. |

Essa progressão é uma estrutura de aprendizagem, não uma exigência de que cada repositório implemente todas as etapas ou de que cada etapa corresponda a uma versão de software.

Um projeto deve avançar quando seu comportamento atual estiver compreendido, documentado e suficientemente verificado. A complexidade não deve ser adicionada apenas para fazer o projeto parecer mais avançado.

## 11. Limitações técnicas e riscos de pesquisa

Cada projeto deve registrar as limitações relevantes para sua implementação e sua fonte.

Entre os possíveis pontos de atenção estão disponibilidade da fonte, limites de requisição, autenticação, tamanho das respostas, paginação, revisões históricas, timestamps ambíguos, respostas incompletas e mudanças nas interfaces externas.

Limitações de implementação devem ser diferenciadas de limites deliberados de escopo. Por exemplo, a ausência de processamento analítico pode ser uma fronteira intencional de um projeto de aquisição, e não uma funcionalidade inacabada.

Riscos e limitações devem ser reavaliados conforme a fonte, a implementação e os objetivos de pesquisa evoluam.

## 12. Progressão do desenvolvimento

A progressão a seguir oferece uma direção comum para a maturidade da pesquisa e da engenharia. Não representa um cronograma obrigatório de releases.

| Etapa | Objetivo principal |
|---|---|
| 0.1 — Fundação | Estabelecer um processo mínimo e documentado de aquisição e preservar os artefatos da fonte. |
| 0.2 — Observabilidade | Aprimorar metadados de coleta, resultados de execução e verificações estruturais. |
| 0.3 — Confiabilidade | Introduzir testes, verificações de integridade e mecanismos de recuperação adequados. |
| 0.4 — Interoperabilidade | Definir e implementar representações ou contratos compartilhados quando justificado. |
| 0.5 — Integração | Conectar projetos independentes de aquisição a componentes downstream. |
| 0.6 — Resultados de pesquisa | Apoiar análise exploratória, observação entre fontes e resultados documentados. |

As etapas podem ser adaptadas às necessidades e à maturidade de cada projeto. Não devem ser interpretadas como compromisso de que todos implementarão todas as capacidades.

## 13. Princípios de pesquisa

A pesquisa de aquisição da EconObs é orientada pelos seguintes princípios:

- **Reprodutibilidade:** os procedimentos devem ser documentados e repetíveis.
- **Rastreabilidade:** artefatos e dados derivados devem permanecer vinculados à fonte e ao contexto da coleta.
- **Transparência:** premissas, transformações e limitações devem ser explícitas.
- **Fidelidade à fonte:** evidências originais devem permanecer distinguíveis das representações derivadas.
- **Minimalismo:** a complexidade deve ser justificada por uma necessidade concreta.
- **Resiliência:** dependências externas e mudanças no comportamento das fontes devem ser consideradas.
- **Interoperabilidade:** projetos independentes devem poder ser integrados por meio de interfaces explícitas.
- **Manutenibilidade:** o software deve permanecer compreensível e revisável ao longo do tempo.
- **Aprendizagem progressiva:** as práticas de engenharia devem evoluir por etapas incrementais e verificáveis.
- **Governança responsável:** mudanças, dependências, licenças e segurança devem ser gerenciadas explicitamente.

## 14. Resultado esperado

O resultado esperado é um ecossistema de projetos independentes de aquisição, compreensíveis e manuteníveis, capazes de preservar evidências provenientes de fontes externas de dados e evoluir para formas mais amplas de integração e observação.

O resultado da pesquisa não se limita ao software funcional. Inclui também métodos documentados, procedimentos reproduzíveis, mudanças rastreáveis, limitações explícitas e o desenvolvimento progressivo do conhecimento em engenharia.

---

**EconObs — Financial Intelligence & Economic Observation**

Pesquisa independente em aquisição automatizada de dados, inteligência financeira e observação econômica reproduzível.
