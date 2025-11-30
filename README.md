# Atividade Prática 06
>
> [Universidade Federal do Ceará (UFC)](https://www.ufc.br/)\
> [Departamento de Computação (DC)](https://dc.ufc.br/pt/)\
> Disciplina: Engenharia de Sistemas Inteligentes (CK0444 – 2025.2)\
> Professor: [Lincoln S. Rocha](http://lattes.cnpq.br/0656977742590515)\
> E-mail: <lincoln@dc.ufc.br>
>

Prática de Melhorias na Pipeline de Modelos

Objetivos da prática:

- Aprofundar o conhecimento sobre pipeline de modelos.
- Remodelagem da pipeline de modelos adicionando mais classificadores.

## 1. Pré-quequisitos

### 1.1. Poetry Instalado

Verifique se o Poetry está instalado no seu terminal de comandos (`shell` ou `console`).

```bash
poetry --version
```

Caso não esteja instalado use o comando a baixo para realizar a instalação:

```bash
pip install poetry
```

### 1.2. Cópia local do Projeto PDS

Você pode obter uma cópia do Projeto PDS no SIGAA ou diretamente no link do [Google Drive](https://drive.google.com/file/d/1kJYO_PQipL5BDKIKDHgbiU-07WQU49JE/view?usp=drive_link).

### 1.3. Visual Studio Code (VS Code)

Recomendamos o uso da IDE VS Code para execução desta prática.

## 2. Roteiro da Prática

### 2.1. Modificando o Set-up de Experimentação

Observe na função `start(...)` que a chamada a `do_benchmark(...)` o parâmetro `selected_models` receve apenas dois modelos `["LRC", "RFC"]`. Altere esse parâmetro para incorporar `SVC` e execute a pipeline de modelos novamente para ver se essa modificação leva a um modelo final de melhor performance. (OBS. a execução desse experimento pode levar várias horas).

**Nota**! Lembre-se de usar o conjunto de dados que levou a melhor performance na construção do modelo na `ATP05`.

### 2.2. Modificando a Janela de Coleta dos Dados

A função `do_benchmark(...)` de `pipeline.py` do projeto `pds-model` estabelece quais modelos serão utilizados no experimento via parâmetro `selected_models` e se será usado ou não o `GridSearchCV` (parâmetro `grid_search`) para a busca otimizada de hiperparâmetros.

A função `do_benchmark(...)` suporta apenas três modelos [`LinearSVC`](https://scikit-learn.org/stable/modules/generated/sklearn.svm.LinearSVC.html), [`LogisticRegression`](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) e [`RandomForestClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html).

O trecho de código abaixo da função `do_benchmark(...)` descreve como o processo de escolha de modelos (em função do parâmetro `selected_models`) e definição dos parâmetros do `GridSearchCV` (parâmetro `grid_search`) para cara modelo a ser considerado no experimento:

```python
(...)
train_models = {"SVC": LinearSVC(),
                "LRC": LogisticRegression(),
                "RFC": RandomForestClassifier()}

models = {i:train_models[i] for i in train_models if i in selected_models}
            
if grid_search:            
    grid_params_list = {
                        "LRC":{"C":[0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1, 5, 10],
                                "penalty":["l1","l2"],
                                "max_iter":[10**7],
                                "fit_intercept":[True],
                                "solver":["liblinear"]},

                        "RFC":{"n_estimators":[5,30,50,75, 100, 150, 200],
                                "max_depth": [4,5,6,7,8,None]},
        
                        "SVC":{"C":[0.01, 0.05, 0.1, 0.5, 1, 5, 10],
                                "max_iter":[10**7]}                             
                        }
else:
    grid_params_list = {"LRC":{}, "RFC":{}, "SVC":{}}

(...)
```

Altere o código acima para acrescentar, pelo menos, mais um classificador ao código. Veja que alterações precisam ser feitas em outras funções (e.g., `make_model(...)` e `start(...)`). Após isso, execute novamente o experimento e veja se houve alguma melhora na performance do modelo gerado. (OBS. a execução desse experimento pode levar várias horas).

### 2.3. Entrega da Tarefa

Agora você deve enviar via SIGAA um a versão final de `pipeline.py` de `pds-model` que leva ao modelo de melhor performance.
