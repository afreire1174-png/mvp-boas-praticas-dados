# MVP 3 – Análise de Dados e Boas Práticas

## Análise Exploratória e Pré-Processamento de Dados de Eventos de Grau de Risco Alto e Crítico no Setor Elétrico

**Autor:** Alexandre Freire Magalhães  
**Instituição:** PUC-Rio  
**Curso:** Pós-graduação em Ciência de Dados  
**Sprint:** Análise de Dados e Boas Práticas  
**Versão:** V1.0 – 20/12/2026

## 1. Apresentação

Este projeto tem como finalidade aplicar técnicas de Ciência de Dados à análise de registros históricos de ocorrências de segurança no setor elétrico, com ênfase nos eventos classificados com grau de risco Alto ou Crítico.

O trabalho representa a continuidade dos MVPs desenvolvidos nos sprints anteriores de Machine Learning e Banco de Dados, aprofundando a análise exploratória, a qualidade dos dados, o pré-processamento, a visualização de informações e as boas práticas de Engenharia de Software para Ciência de Dados.

## 2. Objetivo

Analisar as características e os padrões associados às ocorrências de segurança classificadas com grau de risco Alto ou Crítico, produzindo informações que possam contribuir para a gestão da Segurança do Trabalho e da Segurança Operacional no setor elétrico, especialmente no direcionamento das ações preventivas.

O estudo possui natureza exploratória e descritiva, não contemplando o desenvolvimento de modelos preditivos nesta etapa.

## 3. Perguntas de negócio

O desenvolvimento do MVP foi orientado pelas seguintes perguntas:

- **H1:** Quais agentes causadores apresentam maior número de ocorrências classificadas com grau de risco Alto ou Crítico no setor elétrico?
- **H2:** Como as ocorrências classificadas com grau de risco Alto ou Crítico estão distribuídas ao longo do tempo e entre os diferentes segmentos de atuação do setor elétrico?

As análises também contemplam investigações complementares relacionadas à localização das ocorrências e à qualidade das informações.

## 4. Base de dados

| Característica | Descrição |
|---|---|
| Arquivo utilizado | `BD_Acidentes_MVP3_v1.xlsx` |
| Quantidade de registros | 1.718 |
| Quantidade de variáveis originais | 21 |
| Quantidade de variáveis após o pré-processamento | 22 |
| Período analisado | 2020 a 2025 |
| Unidade de observação | Registro de ocorrência de segurança |
| Domínio | Segurança no setor elétrico |
| Foco da análise | Eventos de grau de risco Alto ou Crítico |

A base de dados foi disponibilizada mediante autorização da empresa para utilização acadêmica, tendo sido submetida ao processo de anonimização durante o MVP de Banco de Dados, desenvolvido no sprint anterior.

A utilização e o compartilhamento da base devem respeitar as condições de autorização, confidencialidade e segurança da informação estabelecidas pela organização.

## 5. Metodologia

O desenvolvimento do projeto contemplou as seguintes etapas:

1. Definição do problema e das perguntas de negócio.
2. Obtenção e compreensão dos dados.
3. Preservação da base original.
4. Avaliação da qualidade e da estrutura dos dados.
5. Análise exploratória e estatística descritiva.
6. Análise das distribuições e relações entre variáveis.
7. Comparação de alternativas de pré-processamento.
8. Implementação e validação das transformações.
9. Construção de visualizações interativas.
10. Consolidação dos resultados, limitações e recomendações.

### 5.1 Decisões de pré-processamento

| Decisão | Descrição |
|---|---|
| D1 | Padronização das variáveis categóricas, com correção de inconsistências de preenchimento e representação textual. |
| D2 | Tratamento analítico das informações ausentes, dos registros com código D e do marcador "-", mediante a criação de visões analíticas complementares. |
| D3 | Criação da variável auxiliar `Evento_Alto_Critico`, facilitando a identificação dos eventos de maior grau de risco. |

As decisões foram fundamentadas na comparação de alternativas, na preservação dos registros originais e na validação da integridade das informações.

## 6. Tecnologias utilizadas

- Python
- Google Colaboratory
- Pandas
- NumPy
- OpenPyXL
- Plotly
- Git e GitHub

## 7. Principais resultados

### 7.1 Caracterização das ocorrências

| Indicador | Resultado |
|---|---:|
| Total de registros | 1.718 |
| Eventos Alto ou Crítico antes da padronização | 344 |
| Eventos Alto ou Crítico após a padronização | 345 |
| Participação dos eventos Alto ou Crítico | 20,08% |
| Eventos Alto ou Crítico da visão selecionada | 241 |
| Eventos Alto ou Crítico da visão de qualidade | 104 |
| Eventos Alto ou Crítico com limitações na identificação do agente causador | 30,14% |

A padronização das informações permitiu corrigir a contabilização dos eventos de maior grau de risco, demonstrando como inconsistências aparentemente simples podem interferir na elaboração dos indicadores.

### 7.2 Principais agentes causadores — H1

Entre os 241 eventos Alto ou Crítico da visão selecionada, destacaram-se:

| Agente causador | Registros |
|---|---:|
| Eletricidade | 40 |
| Carro – Colisão | 29 |
| Moto – Queda | 26 |
| Golpeado por | 23 |
| Carro – Capotamento | 22 |

Esses cinco agentes representam, conjuntamente, 58,09% dos eventos da visão selecionada.

A interpretação desses resultados deve considerar que 104 dos 345 eventos Alto ou Crítico apresentam limitações relacionadas à identificação do agente causador.

### 7.3 Distribuição das ocorrências — H2

- O segmento de Transmissão apresentou a maior quantidade de eventos Alto ou Crítico, com 153 registros, correspondentes a 44,35% do universo analisado.
- O ano de 2025 apresentou a maior quantidade absoluta de eventos Alto ou Crítico, com 122 registros.
- O ano de 2023 apresentou a maior participação proporcional de eventos Alto ou Crítico em relação ao total de ocorrências registradas naquele ano.
- Entre as combinações de segmento e local, destacaram-se as ocorrências de Transmissão nas instalações da empresa, em vias públicas e em áreas rurais.

Os resultados contribuem para a identificação de concentrações de ocorrências e para o direcionamento de análises e ações preventivas.

### 7.4 Validação do pré-processamento

O pré-processamento preservou a totalidade dos registros da base original e resultou em três visões analíticas complementares.

| Visão analítica | Total de registros | Eventos Alto ou Crítico |
|---|---:|---:|
| Visão geral | 1.718 | 345 |
| Visão selecionada | 1.131 | 241 |
| Visão de qualidade | 587 | 104 |

As 18 verificações finais apresentaram resultados conformes, confirmando a preservação dos registros, a consistência das transformações e a complementaridade das visões analíticas.

## 8. Limitações

A interpretação dos resultados deve considerar:

- Ausência de indicadores de exposição aos riscos e de informações sobre horas-homem trabalhadas.
- Possibilidade de subnotificação de ocorrências.
- Diferentes níveis de maturidade da cultura de Segurança Operacional.
- Inconsistências e ausência de informações em determinados registros.
- Impossibilidade de recuperar a identificação dos agentes causadores associados aos registros com código D, valores ausentes ou marcador "-".
- Ausência de um identificador técnico único na base atual.
- Possíveis diferenças metodológicas na classificação das ocorrências ao longo do período analisado.

As frequências observadas não devem ser interpretadas isoladamente como indicadores de desempenho de segurança, nem permitem estabelecer relações de causa e efeito.

## 9. Estrutura do repositório e reprodução das análises

### Arquivos do projeto

- `README.md` – Apresentação e documentação do projeto.
- `MVP_Boas_Praticas_Dados_Setor_Eletrico.ipynb` – Notebook principal, contendo os códigos, análises, visualizações, decisões metodológicas, validações e conclusões.

### Acesso ao notebook

- [Notebook no GitHub](https://github.com/afreire1174-png/mvp-boas-praticas-dados/blob/main/MVP_Boas_Praticas_Dados_Setor_Eletrico.ipynb)
- [Notebook no Google Colab](https://colab.research.google.com/drive/1sSLmo9fSu71I9yzdc0cvSAQYDIGDyL4d)

### Reprodução das análises

Para reproduzir os resultados:

1. Abrir o notebook no Google Colab.
2. Selecionar a opção de execução integral do notebook.
3. Carregar o arquivo autorizado `BD_Acidentes_MVP3_v1.xlsx` quando solicitado no item 3.4.
4. Aguardar a execução das células.
5. Conferir os resultados e as verificações de integridade apresentadas no notebook.

O acesso à base de dados deverá respeitar as condições de autorização da organização responsável pelas informações.

## 10. Acompanhamento do desenvolvimento

- [x] Definição do problema
- [x] Obtenção dos dados
- [x] Preparação inicial da base
- [x] Análise exploratória dos dados
- [x] Pré-processamento e comparação de alternativas
- [x] Consolidação das visualizações
- [x] Aplicação de boas práticas de Engenharia de Software
- [x] Validação das transformações
- [x] Execução integral do notebook
- [x] Conclusão e revisão final

## 11. Considerações finais

O desenvolvimento deste MVP permitiu aprofundar a aplicação da Ciência de Dados à análise de ocorrências de Segurança Operacional no setor elétrico, integrando os conhecimentos adquiridos nas disciplinas de Análise Exploratória e Pré-Processamento de Dados, Visualização de Informação e Engenharia de Software para Ciência de Dados.

Um dos principais aprendizados foi compreender que a qualidade dos indicadores depende diretamente da qualidade das informações utilizadas. Mesmo inconsistências aparentemente simples podem interferir nos agrupamentos e comprometer a interpretação dos resultados.

A utilização de visões analíticas complementares demonstrou a importância de conciliar as necessidades das análises com a preservação das informações originais e a transparência das limitações identificadas.

Sob a perspectiva da Segurança Operacional, os resultados obtidos podem contribuir para o aprimoramento das análises de riscos, a revisão dos procedimentos operacionais, a capacitação dos trabalhadores e o direcionamento das ações preventivas.

Como oportunidade de evolução, destaca-se a necessidade de aprimorar a qualidade e a padronização das informações na origem, fortalecer a cultura de comunicação das ocorrências e incorporar indicadores de exposição aos riscos.

Mais do que produzir indicadores, a aplicação da Ciência de Dados na Segurança Operacional representa uma oportunidade de transformar informações em conhecimento e conhecimento em ações efetivas de prevenção de acidentes.

## 12. Autor

**Alexandre Freire Magalhães**

Engenheiro eletricista com experiência profissional no setor elétrico e atuação nas áreas de Segurança Operacional, Normatização e Conformidade Operacional.

Pós-graduando em Ciência de Dados pela PUC-Rio.
