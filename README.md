# ProvadoDgLindo

# Sistema Simples de Supervisão de Produção

## 📌 Descrição

Este é um programa simples em **Python** que simula um sistema básico de **supervisão de produção por hora**.
O usuário informa a quantidade de peças produzidas em 5 períodos, e o sistema gera um **relatório final** com estatísticas da produção.

O programa calcula automaticamente:

* Total de peças produzidas
* Média de produção por período
* Maior valor de produção
* Menor valor de produção

Além disso, o usuário pode escolher **reiniciar o programa** ou **encerrá-lo** ao final da execução.

---

## ⚙️ Funcionalidades

* Entrada de produção em 5 períodos
* Validação para impedir valores negativos ou zero
* Tratamento de erro para entradas não numéricas
* Cálculo automático de estatísticas
* Relatório final da produção
* Opção de reiniciar o sistema

---

## 🧮 Estatísticas Calculadas

O programa apresenta:

* **Total de produção:** soma de todas as peças produzidas.
* **Média de produção:** média das peças produzidas por período.
* **Maior produção:** maior valor inserido.
* **Menor produção:** menor valor inserido.

---

## 🖥️ Exemplo de Execução

```
=== Sistema de supervisão ===

Digite a quantidade de peças produzidas:
50
Digite a quantidade de peças produzidas:
60
Digite a quantidade de peças produzidas:
45
Digite a quantidade de peças produzidas:
70
Digite a quantidade de peças produzidas:
55

---RELATÓRIO FINAL---

Total de peças Produzidas por hora: 280 Peças

Média da Produção de peças por hora:
56.0

Maior valor da Produção:
70

Menor valor da Produção:
45

Deseja refazer? s/n:
```

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* Biblioteca padrão:

  * `time`

---

## 📂 Estrutura do Código

Funções principais:

* `media()` → Calcula a média dos valores inseridos
* `maior()` → Retorna o maior valor da lista
* `menor()` → Retorna o menor valor da lista

Estruturas utilizadas:

* Lista para armazenar os períodos
* Laço `while` para repetir o programa
* Laço `for` para coletar os 5 valores
* `try/except` para tratar erros de entrada

---

## 🚀 Como Executar

1. Instale o **Python 3**.
2. Salve o arquivo como:

```
supervisao_producao.py
```

3. Execute no terminal:

```
python supervisao_producao.py
```

---

## 📚 Possíveis Melhorias

Algumas melhorias que podem ser implementadas no futuro:

* Permitir definir quantos períodos o usuário deseja registrar
* Salvar os dados em arquivo `.txt` ou `.csv`
* Criar gráficos de produção
* Interface gráfica
* Dashboard de produção

---

## 👨‍💻 Autor

Projeto desenvolvido para prática de **lógica de programação em Python**.
