# Introdução
Os Guias de Uso fornecem instruções detalhadas sobre como utilizar as funcionalidades do ComprasGov Insights. Abaixo, você encontrará tutoriais sobre as principais funcionalidades.

# Exploração de Dados

Para explorar os dados disponíveis no ComprasGov Insights:

-. Carregar Dados:
Utilize os notebooks disponíveis no diretório notebooks para carregar e visualizar os dados:
```python
import pandas as pd
data = pd.read_csv('data/compras.csv')
```

- Análise Descritiva:

Realize análises descritivas básicas para entender a distribuição dos dados:

```python
data.describe()
```

# Criação de Modelos

Para criar modelos de IA:

- Preparar os Dados:

Prepare os dados para a modelagem:

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

- Treinar o Modelo:

Treine o modelo utilizando algoritmos de machine learning:

```python
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier()
model.fit(X_train, y_train)
```

# Visualização de Resultados

Para visualizar os resultados das análises e modelos:

- Criação de Gráficos:

Utilize bibliotecas como Matplotlib ou Seaborn para criar gráficos:

```python
import matplotlib.pyplot as plt
plt.figure(figsize=(10, 6))
plt.hist(data['column_name'])
plt.show()
```

# Utilização das APIs

Para utilizar as APIs abertas do ComprasGov:

- Autenticação:

Configure as credenciais de API no arquivo .env.

- Requisições de API:

Realize requisições utilizando bibliotecas como Requests:

```python
import requests
response = requests.get('https://api.comprasgov.gov.br/data', headers={'Authorization': 'Bearer ' + API_KEY})
data = response.json()
```