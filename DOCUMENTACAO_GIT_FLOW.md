# Documentação do Git Flow

## 1. Sobre o projeto

O projeto é um Gerenciador de Tarefas desenvolvido com Python e Flask.

Repositório: https://github.com/vetaras/github-flow

Para organizar o desenvolvimento, foi utilizado o Git Flow.

## 2. Por que escolhi o Git Flow?

Escolhi esse fluxo porque o projeto possui etapas de desenvolvimento e preparação de versões, e o Git Flow ajuda a manter essas etapas organizadas e separadas.


## 3. Branches utilizadas

- main: guarda a versão principal e estável do projeto.
- develop: recebe as alterações do desenvolvimento.
- feature/estrutura-inicial: foi usada para criar a estrutura inicial do projeto.
- release/1.0.0: foi usada para preparar a primeira versão do projeto.

## 4. Como utilizei o Git Flow?

Primeiro, criei a branch `develop` a partir da `main`.

Depois, criei a branch `feature/estrutura-inicial` para desenvolver a estrutura do projeto. Quando terminei, integrei essa branch à `develop` usando merge.

Em seguida, criei a `release/1.0.0` para preparar a versão. Depois, integrei a release à `main` e também à `develop`.

As alterações foram registradas em commits com mensagens que descrevem o que foi feito.

## 5. Evidências no GitHub

O uso do Git Flow pode ser observado nas branches e no histórico de commits do repositório.

Alguns exemplos:

- `4301d80`: criação da estrutura inicial.
- `3994ccf`: integração da feature na develop.
- `7fc7440`: registro das notas da versão 1.0.0.
- `05c61fa`: integração da release na main.
- `6689bd6`: sincronização da release com a develop.

As integrações foram feitas pelo terminal utilizando comandos Git, sem Pull Requests.
