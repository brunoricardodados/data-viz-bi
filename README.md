# Strategic Project Portfolio Dashboard (CAPEX Management)

**Contexto de Negócio:** Gestão de um portfólio de 450 projetos ativos com orçamento de investimento (CAPEX) e riscos associados de R$ 175 milhões. O objetivo foi sair do controle tabular tradicional para uma visão analítica que permitisse identificar gargalos de execução, ineficiência financeira e custos afundados (sunk costs).

## Engenharia Visual e Atributos Pré-Atentivos

O diferencial deste projeto reside na aplicação consciente de Atributos Pré-Atentivos — características visuais que o cérebro humano processa antes do pensamento consciente — para acelerar a tomada de decisão.

A estratégia de visualização foi estruturada em:

* **Cor (Status e Risco):** Uso de paletas semânticas para identificação imediata de projetos "Em Risco" versus "No Prazo" e estágios de execução.
* **Tamanho e Posição (Magnitude):** Aplicação em Bubble Charts e Barras para representar o volume financeiro (Orçamento/Gasto), permitindo comparação instantânea de escala entre departamentos.
* **Orientação Espacial (Temporal):** Uso de eixos horizontais para linhas do tempo e cronogramas de execução.
* **Intensidade (Heatmaps):** Variação de saturação para destacar concentrações de gasto por cruzamento de Departamento versus Programa.

## Análises e Insights Gerados

O dashboard respondeu a perguntas críticas de negócio através de quatro visões principais:

### 1. Fronteira de Eficiência (Scatter Plot)
Cruzamento entre percentual de Avanço Físico e percentual de Gasto Financeiro.
* **Insight:** Identificação de anomalias operacionais — projetos com alto consumo de orçamento (acima de 80%) mas baixo progresso físico (abaixo de 50%), sinalizando ineficiência grave.
* **Técnica:** A linha central define a fronteira de eficiência esperada; bolhas distantes da linha indicam desvio de performance.

### 2. Risco Financeiro e Cancelamentos
Análise de Sunk Cost (Custo Afundado).
* **Insight:** R$ 28 milhões foram consumidos em projetos que posteriormente foram cancelados (7% do CAPEX total).
* **Causa Raiz:** Uma VP específica foi identificada como responsável por 18% do volume de cancelamentos, sugerindo falhas no processo de Kick-off ou especificação nessa área.

### 3. Distribuição de Investimento
Matriz de alocação de recursos por Departamento e Executivo.
* **Discrepância:** O departamento de Auditoria apresentou um comportamento anômalo: menor número de projetos (16), mas orçamento superior a áreas complexas como RH e Compliance.
* **Concentração:** As áreas Comercial e Tecnologia consomem, sozinhas, mais de 50% do orçamento total.

### 4. Governança de Prazos
Monitoramento de atrasos (SLA).
* **Insight:** 60% dos atrasos estão concentrados em apenas três áreas: Tecnologia, Comercial e Operações.

## Conclusões e Recomendações Estratégicas

Com base na visualização de dados, foram propostas ações corretivas imediatas:

1.  **Auditoria de Processos:** Revisão mandatória de projetos com menos de 50% de avanço físico e alto consumo financeiro.
2.  **Gestão de Risco:** Foco na VP com maior taxa de cancelamento para estancar o desperdício de CAPEX.
3.  **Realocação de Verba:** Redirecionamento de R$ 30 milhões (saldo de cancelados) para projetos prioritários para garantir a execução orçamentária anual.

**Conceitos:** Data Storytelling, Business Analytics, KPI Dashboard, Gestão de Portfólio (PPM).