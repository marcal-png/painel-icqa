# Painel SA e Lost

Dashboard em Python para analisar tarefas de Stock Audit (SA) e Lost: onde o item foi encontrado, a taxa de conciliação e o desempenho por equipe.

> Os dados deste projeto são **simulados**. Os nomes, líderes e CDs são fictícios.

## Funcionalidades

- Classificação automática de cada tarefa
- KPIs: tarefas SA e Lost, Near, Lost falso, Lost confirmado e conciliação
- Filtros por dia, hora, turno, líder, CD, corredor e rep
- Rankings de SA e Lost em percentual
- Conciliação por dia e por hora
- Atualização a cada 1 hora (com a página aberta) ou pelo botão
- Exportação das tarefas filtradas em CSV
- Modelo experimental para prever falhas do SA

## Tecnologias

Python, Streamlit, pandas, NumPy, Plotly e scikit-learn.

## Como rodar (Linux)

Dentro da pasta do projeto:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Acesse `http://localhost:8501`.

Para testar o modelo:

```bash
python ml.py
```

## Estrutura

| Arquivo | Função |
|---|---|
| `dados.py` | Gera os dados simulados |
| `regras.py` | Classifica cada tarefa |
| `metricas.py` | Calcula KPIs e rankings |
| `app.py` | Dashboard |
| `banco.py` | Lê do banco, CSV ou simulação |
| `ml.py` | Teste do modelo |

## Regras de classificação

| Status | Quando acontece |
|---|---|
| Lost falso N1 (Picking) | SA achou no local |
| Near | SA ou Lost achou no endereço vizinho |
| Lost falso N2 (SA) | Lost achou no local |
| Falha SA e Lost | Found posterior no mesmo local |
| Movimentação sem bipagem | Found posterior em outro local |
| Lost confirmado | Nenhuma etapa achou o item |

**Conciliação** = 100% − (Lost confirmado ÷ total de tarefas × 100)

## Como usar dados reais

Há dois caminhos. Os dois exigem autorização da empresa.

| Caminho | Quando usar | O que fazer |
|---|---|---|
| Arquivo CSV | Você só consegue exportar relatórios | Seguir os passos abaixo |
| Banco de dados | Você tem acesso SQL somente leitura | Ver "Conectando o banco de dados real" |

### Pelo CSV

1. Exporte do sistema as tarefas do período.
2. Renomeie as colunas e converta os resultados conforme a seção "Formato dos dados".
3. Salve como `tarefas.csv`, separado por **vírgula**, em UTF-8, na pasta do projeto. A data deve ficar assim: `2026-12-23 14:30:00`.
4. Clique em **Atualizar agora** no painel.
5. Compare os totais de um dia com o relatório oficial.

Se o `banco.py` estiver ligado ao painel, ele usa o banco enquanto existir o `.streamlit/secrets.toml`. Para usar o CSV, renomeie esse arquivo.

Exemplo de `tarefas.csv` (fictício):

```csv
ID_Tarefa,DataHora,Corredor,Ciclica_Divergente,Rep_Picking,Rep_SA,Result_SA,Rep_Lost,Result_Lost,Result_Found,Turno,Lider,CD
1,2026-12-23 08:10:00,Rua A,False,Rep 01,Rep 02,local,,,,Manhã,Líder 01,CD 1
2,2026-12-23 15:40:00,Rua B,False,Rep 03,Rep 02,nao,Rep 04,nao,sem,Tarde,Líder 01,CD 1
```

## Formato dos dados

O CSV ou a consulta do banco precisa ter as colunas:

`ID_Tarefa`, `DataHora`, `Corredor`, `Ciclica_Divergente`, `Rep_Picking`, `Rep_SA`, `Result_SA`, `Rep_Lost`, `Result_Lost`, `Result_Found`

Opcionais: `Turno`, `Lider`, `CD`.

- `Result_SA` e `Result_Lost`: `local`, `near` ou `nao`
- `Result_Found`: `local`, `outro` ou `sem`
- Etapas que não aconteceram ficam vazias

## Conectando o banco de dados real

Antes de tudo, peça autorização à empresa e um usuário **somente leitura**. O banco precisa ser acessível por SQL.

**1. Instale a biblioteca e o driver do seu banco**

```bash
pip install sqlalchemy psycopg2-binary   # PostgreSQL
pip install sqlalchemy pymysql           # MySQL
pip freeze > requirements.txt
```

**2. Guarde o endereço do banco em `.streamlit/secrets.toml`**

```toml
[banco]
url = "postgresql+psycopg2://USUARIO:SENHA@SERVIDOR:5432/NOME_DO_BANCO"
```

Para MySQL: `mysql+pymysql://USUARIO:SENHA@SERVIDOR:3306/NOME_DO_BANCO`

**Nunca publique esse arquivo.** Adicione ao `.gitignore`:

```bash
echo ".streamlit/secrets.toml" >> .gitignore
```

**3. Ajuste a consulta no `banco.py`**

Troque o nome da tabela e das colunas pelos reais. No MySQL, troque as aspas duplas dos apelidos por crases. Se os resultados vierem com outros textos, converta para `local`, `near`, `nao`, `outro` e `sem`.

**4. Ligue o `banco.py` ao painel**

No `app.py`, acrescente junto aos imports:

```python
from banco import carregar_dados
```

Dentro da função `carregar()`, apague o bloco que vai de `arquivo = Path(...)` até `dados = gerar_dados()` e coloque:

```python
    dados = carregar_dados()
```

**5. Confira antes de confiar**

Compare os totais de um dia com o relatório oficial. Se `Lider` ou `CD` não existirem no banco, remova as duas linhas da consulta, mas lembre que o painel preencherá **valores fictícios**.

## Limitações

- Achar o item depois não prova erro do rep: ele pode ter sido movido entre as bipagens. O histórico de movimentação ainda não é considerado.
- O modelo foi testado apenas com dados simulados.
- Não publique dados reais de operação ou de colaboradores sem autorização da empresa.

## Autor

Marçal Oliveira, estudante de Análise e Desenvolvimento de Sistemas.
# painel-icqa
