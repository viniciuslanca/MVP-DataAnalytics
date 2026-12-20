# MVP-DataAnalytics
Repositório da matéria de Análise de Dados e Boas Práticas do curso de Pós-Graduação em Ciência de Dados e Analytics

## Sobre o projeto
Análise exploratória e pré-processamento dos dados de alunos por escola da rede estadual de ensino do Rio de Janeiro (SEEDUC-RJ), anos de 2025 e 2026. O trabalho investiga como a oferta da rede se distribui pelo território do estado:

- **H1:** a proporção de alunos no noturno e no tempo integral difere entre região metropolitana e interior, e entre escolas urbanas e rurais?
- **H2:** o número de alunos por turma varia entre as regionais e entre região metropolitana e interior?
- **H3:** há menos alunos na 3ª série do que na 1ª série do ensino médio regular, e essa relação varia entre as regionais?

A análise é descritiva e não treina modelos. Ao final, gera uma base limpa com uma linha por escola e ano.

## Conteúdo
| Arquivo | Descrição |
|---|---|
| `MVP_SEEDUC_trabalho.ipynb` | Notebook com o trabalho completo: problema, dicionário, diagnóstico, figuras, decisões de pré-processamento (D1–D3) e conclusão |
| `dados/microdados_seeduc_06_2025-1.csv` | Quantitativo de alunos por escola, 2025 (original, sem alteração) |
| `dados/microdados_escolas_seeduc_2026.csv` | Quantitativo de alunos por escola, 2026 (original, sem alteração) |

## Fonte dos dados
SEEDUC-RJ, conjunto "Informações Pedagógicas", Portal de Dados Abertos do Estado do Rio de Janeiro: https://dadosabertos.rj.gov.br/dataset/informacoes-pedagogicas. Licença ODC-PDDL (domínio público). Arquivos publicados em 15/06/2026 e obtidos em 13/12/2026.

## Como executar
1. Abra `MVP_SEEDUC_trabalho.ipynb` no Google Colab.
2. Execute todas as células (Ambiente de execução → Executar tudo).

O notebook lê os CSVs diretamente pelas URLs raw deste repositório. Não é preciso baixar arquivos, criar conta ou informar credenciais. Bibliotecas usadas: pandas, NumPy, Matplotlib e seaborn (versões impressas na seção 3 do notebook).
