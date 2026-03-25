# 📖 Guia de Consulta: Análise de Preços de Casas (King County)

Este guia foi criado para ajudar você a entender o **objetivo de cada célula de código** que você já executou nos primeiros módulos do seu notebook. Ótimo para usar como material de apoio no NotebookLM!

---

## 🛠️ **Módulo 1: Importação de Dados**
O objetivo deste módulo é trazer os dados para o ambiente e garantir que temos as ferramentas necessárias.

1.  **Célula de Instalação (`%pip install`)**:
    *   **O que faz**: Instala o `scikit-learn` ou `seaborn` se não estiverem presentes.
    *   **Objetivo**: Garantir que as funções matemáticas e de gráficos funcionem sem dar erro de "Módulo não encontrado".

2.  **Célula de Download (`download(...)`)**:
    *   **O que faz**: Baixa o arquivo `.csv` da internet para o seu disco.
    *   **Objetivo**: Adquirir a base de dados para começar a análise. *(Como você já tinha o arquivo, deixamos apenas a variável `file_name = r"caminho_absoluto"`)*.

3.  **Célula de Leitura (`pd.read_csv`)**:
    *   **O que faz**: Carrega o arquivo local na memória do Python como um `DataFrame` (tabela), salvando-o na variável `df`.
    *   **Objetivo**: Permitir que façamos perguntas aos dados usando comandos de programação.

4.  **Células de Perfil (`df.dtypes` e `df.describe()`)**:
    *   **O que faz**: Mostra os tipos de cada coluna e faz um resumo matemático (média, mínimo, máximo, desvio padrão).
    *   **Objetivo**: Entender o perfil das casas (ex: quantos quartos em média) e ver se os dados numéricos estão consistentes.

---

## 🧹 **Módulo 2: Tratamento de Dados (Data Wrangling)**
O objetivo é limpar os dados para que os modelos de IA não se confundam com informações inúteis ou vazias.

1.  **Célula de Remoção (`df.drop(["id", "Unnamed: 0"])`)**:
    *   **O que faz**: Exclui colunas de identificação.
    *   **Objetivo**: O `id` da casa é só um número sequencial, não ajuda a prever o preço. Retirar dados inúteis melhora a performance e a precisão do modelo.

2.  **Célula de Contagem de Nulos (`df.isnull().sum()`)**:
    *   **O que faz**: Conta quantos dados estão faltando (`NaN`) em cada coluna.
    *   **Objetivo**: Identificar buracos na tabela antes que eles causem erros nos cálculos.

3.  **Células de Preenchimento (`fillna(mean)`)**:
    *   **O que faz**: Pega a média de quartos e banheiros e coloca onde estava vazio.
    *   **Objetivo**: Manter a linha de dados ativa sem distorcer a estatística geral, pois deletar linhas com nulos reduziria o tamanho da sua base de dados.

---

## 📊 **Módulo 3: Análise Exploratória (EDA)**
O objetivo é achar padrões visuais e correlações para saber quais variáveis importam de verdade para o preço.

1.  **Célula de Frequência (`value_counts()`) para `floors`**:
    *   **O que faz**: Lista quantos imóveis têm 1 andar, 1.5 andar, 2 andares, etc.
    *   **Objetivo**: Entender a distribuição da tipologia das casas na região.

2.  **Célula de Gráfico de Caixa (`sns.boxplot`)**:
    *   **O que faz**: Compara os preços de casas com ou sem vista para o mar (`waterfront`).
    *   **Objetivo**: Visualizar se "ter vista para o mar" empurra o preço da casa para cima. Os pontos fora da caixa são os *outliers* (casas muito caras ou muito baratas).

3.  **Célula de Regressão (`sns.regplot`)**:
    *   **O que faz**: Desenha um gráfico de dispersão com uma linha reta vermelha cruzando os pontos.
    *   **Objetivo**: Se a linha sobe da esquerda para a direita (como em `sqft_living`), significa que **quanto maior a casa, maior o preço**. Isso confirma a correlação visualmente.

---

*💡 **Dica**: Este arquivo `.md` pode ser carregado no NotebookLM para que você faça perguntas como "Por que preenchemos os nulos com a média?" ou gerar áudios sobre o processo de limpeza de dados!*
