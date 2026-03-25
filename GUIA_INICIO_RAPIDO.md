# Guia rapido para rodar Python e Jupyter no VS Code

## 1) Abrir a pasta certa
Abra no VS Code a pasta `data_analysis` (nao a pasta acima dela).

## 2) Instalar extensoes (se pedir)
Quando o VS Code mostrar recomendacoes, clique em **Install All**.

## 3) Selecionar o Python do projeto
No canto inferior direito do VS Code, clique na versao do Python e escolha:

`.venv\\Scripts\\python.exe`

## 4) Abrir um notebook (.ipynb)
Abra qualquer arquivo `.ipynb` em `notebooks/`.

No topo do notebook, em **Kernel**, escolha o mesmo Python do projeto (`.venv`).

## 5) Rodar celulas
Use:
- Botao **Run All** para executar tudo
- Ou **Shift + Enter** para executar uma celula

## 6) Se aparecer erro de pacote faltando
Abra o terminal no VS Code e rode:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 7) Se o kernel nao aparecer
1. Feche e abra o VS Code
2. Abra novamente o notebook
3. Clique em **Kernel** e selecione o Python da `.venv`

## Estrutura configurada
- Ambiente virtual: `.venv`
- Dependencias: `requirements.txt`
- Configuracao do VS Code: `.vscode/settings.json`
