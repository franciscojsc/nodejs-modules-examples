# Módulos em Node.js: Tipos e Diferenças

Este repositório contém os exemplos práticos do artigo **"Módulos em Node.js: Tipos, Diferenças e Exemplos Práticos"**.

## Estrutura do Projeto

O projeto está organizado por tópicos:

- `01-core-modules/`: Exemplos de módulos nativos do Node.js (como `os`).
- `02-local-modules/`: Como criar e importar seus próprios módulos.
- `03-third-party-modules/`: Uso de pacotes externos via NPM (exemplo com `colors`).
- `04-commonjs/`: O padrão tradicional `require` e `module.exports`.
- `05-es-modules/`: O padrão moderno `import` e `export`.

## Como Executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado.

### Instalação

Clone o repositório e instale as dependências:

```bash
npm install
```

### Executando os Exemplos

Você pode executar cada arquivo individualmente usando o Node.js.

#### 1. Módulos Nativos

```bash
node 01-core-modules/os-example.js
```

#### 2. Módulos Locais

```bash
node 02-local-modules/app.js
```

#### 3. Módulos de Terceiros

```bash
node 03-third-party-modules/colors-example.js
```

#### 4. CommonJS

```bash
node 04-commonjs/index.js
```

#### 5. ES Modules

```bash
node 05-es-modules/main.mjs
node 05-es-modules/teste.mjs
```
