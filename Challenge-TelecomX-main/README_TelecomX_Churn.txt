
Análise de Evasão de Clientes (Churn) da TelecomX

Este notebook contém uma análise exploratória dos dados de clientes da TelecomX com o objetivo de identificar padrões associados à evasão de clientes (Churn).

Conjunto de Dados
O conjunto de dados utilizado é o TelecomX_Data.json, contendo informações sobre clientes de uma empresa de telecomunicações, incluindo dados demográficos, serviços contratados, informações de conta e status de churn.

Análise Realizada
O notebook aborda as seguintes etapas:

- Extração e Limpeza de Dados: Carregamento dos dados, combinação de estruturas aninhadas, renomeação de colunas, tratamento de valores nulos e "falso nulos".
- Transformação de Dados: Criação de novas colunas (e.g., cobranças diárias) e conversão de tipos de dados.
- Análise Exploratória:
  - Comparativo entre clientes idosos e não idosos em relação a tempo de permanência e cobranças.
  - Análise da distribuição de clientes e taxas de cancelamento por gênero.
  - Comparativo entre clientes com pacote de serviços completo e incompleto e suas taxas de cancelamento.
  - Identificação dos métodos de pagamento mais comuns entre clientes que cancelaram.
  - Análise da distribuição de variáveis numéricas (Meses_Permanencia, Cobranca_Total) para clientes que cancelaram e não cancelaram, incluindo visualizações (histogramas).
  - Determinação do grupo com a maior taxa de cancelamento.
- Visualizações: Geração de gráficos (barras, histogramas) para ilustrar os principais achados.
- Relatório Final: Compilação das descobertas, conclusões e recomendações.

Principais Descobertas

- Clientes com menor tempo de permanência e aqueles sem um pacote de serviços completo tendem a ter maior probabilidade de cancelar.
- O método de pagamento "Electronic check" está significativamente associado a clientes que cancelaram.
- Gênero e status de idoso (considerados isoladamente em algumas análises) parecem ter menor impacto direto na taxa de cancelamento em comparação com o tempo de permanência e o tipo de pacote.
- O grupo com a maior taxa de cancelamento identificada foi o de Clientes com Pacote Incompleto.

Como Executar o Notebook

1. Abra o notebook em um ambiente Python com as bibliotecas necessárias instaladas (pandas, numpy, matplotlib).
2. Execute as células sequencialmente para replicar a análise.
3. Certifique-se de que o arquivo de dados TelecomX_Data.json esteja acessível (neste caso, carregado diretamente da URL).

Relatório Detalhado
Consulte a seção "📄 Relatório Final" dentro do notebook para uma descrição mais aprofundada das análises, conclusões e recomendações.
