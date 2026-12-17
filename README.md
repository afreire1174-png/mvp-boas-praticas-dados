# MVP 3 – Análise de Dados e Boas Práticas
## Análise de Ocorrências de Segurança no Setor Elétrico

**Autor:** Alexandre Freire  
**Instituição:** PUC-Rio  
**Curso:** Pós-graduação em Ciência de Dados  
**Sprint:** Análise de Dados e Boas Práticas  
**Ano:** 2026

## 1. Apresentação

Este projeto tem como finalidade aplicar técnicas de Ciência de Dados
à análise de registros históricos de ocorrências de segurança no setor
elétrico, com ênfase nos eventos classificados com grau de risco Alto
ou Crítico.

O trabalho representa a continuidade dos MVPs desenvolvidos nos
sprints anteriores de Machine Learning e Banco de Dados, aprofundando
a análise exploratória, a qualidade dos dados, a visualização de
informações e as boas práticas de Engenharia de Software.

## 2. Objetivo

Analisar as características e os padrões associados às ocorrências
de segurança classificadas com grau de risco Alto ou Crítico,
produzindo informações que possam contribuir para a gestão da
Segurança do Trabalho e da Segurança Operacional no setor elétrico.

## 3. Perguntas de negócio

A investigação está direcionada à identificação dos principais
agentes causadores, à distribuição temporal das ocorrências e às
relações entre os graus de risco e os segmentos de atuação do
setor elétrico.

As hipóteses H1 e H2 estão detalhadas no notebook do projeto.

## 4. Base de dados

| Característica | Descrição |
|---|---|
| Base original deste MVP | BD_Acidentes_MVP3_v1.xlsx |
| Quantidade de registros | 1.718 |
| Quantidade de variáveis | 21 |
| Período analisado | 2020 a 2025 |
| Domínio | Segurança no setor elétrico |
| Foco da análise | Ocorrências de grau de risco Alto ou Crítico |

A base de dados foi disponibilizada mediante autorização da empresa,
tendo sido submetida ao processo de anonimização durante o MVP de
Banco de Dados, desenvolvido no sprint anterior.

## 5. Metodologia

O desenvolvimento do projeto contempla as seguintes etapas:

- Definição do problema.
- Obtenção e compreensão dos dados.
- Preservação da base original.
- Análise exploratória dos dados.
- Identificação de inconsistências.
- Análise das distribuições e relações entre variáveis.
- Pré-processamento dos dados.
- Visualização das informações.
- Aplicação de boas práticas de Engenharia de Software.
- Avaliação dos resultados.

## 6. Tecnologias utilizadas

- Python
- Google Colaboratory
- Pandas
- Git
- GitHub
- Bibliotecas de visualização de dados

## 7. Principais resultados preliminares

A análise exploratória permitiu identificar:

- 1.718 ocorrências registradas no período analisado.
- 345 ocorrências classificadas com grau de risco Alto ou Crítico.
- Participação de 20,08% dessas ocorrências na base de dados.
- Relevância das ocorrências relacionadas à eletricidade,
  aos veículos e às quedas com diferença de nível.
- Maior quantidade absoluta de ocorrências de Alto ou Crítico
  grau de risco em 2025.
- Maior participação proporcional dessas ocorrências em 2023.
- Concentração de ocorrências de maior grau de risco
  no segmento de Transmissão.
- Inconsistências no preenchimento de determinadas variáveis.

Esses resultados evidenciam o potencial da Ciência de Dados
como instrumento de apoio à gestão da segurança e ao
direcionamento das ações preventivas.

## 8. Limitações

A interpretação dos resultados deve considerar:

- Ausência de indicadores de exposição aos riscos.
- Ausência de informações sobre horas-homem trabalhadas.
- Possibilidade de subnotificação de ocorrências.
- Diferentes níveis de maturidade da cultura de segurança.
- Inconsistências e ausência de informações em determinados registros.

As frequências observadas não devem ser interpretadas
isoladamente como indicadores de desempenho de segurança.

## 9. Estrutura do repositório

- README.md – Apresentação e documentação do projeto.
- MVP_Boas_Praticas_Dados_Setor_Eletrico.ipynb – Notebook principal.

A estrutura do repositório será complementada conforme
o desenvolvimento das próximas etapas.

## 10. Acompanhamento do desenvolvimento

- [x] Definição do problema
- [x] Obtenção dos dados
- [x] Preparação inicial da base
- [x] Análise exploratória dos dados
- [ ] Pré-processamento e decisões
- [ ] Consolidação das visualizações
- [ ] Consolidação das boas práticas de Engenharia de Software
- [ ] Conclusão e autoavaliação

## 11. Considerações finais

O projeto encontra-se em desenvolvimento. Os resultados,
as decisões de pré-processamento e as conclusões finais
serão consolidados após a conclusão das etapas previstas.

## 12. Autor

**Alexandre Freire**

Engenheiro eletricista com experiência profissional no setor
elétrico e atuação nas áreas de Segurança Operacional,
Normatização e Conformidade Operacional.

Pós-graduando em Ciência de Dados pela PUC-Rio.
