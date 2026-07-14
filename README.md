# Quadro de Disponibilidade de Equipamentos

Sistema web com autenticação para registrar e visualizar em tempo real a
disponibilidade de equipamentos industriais — um mural digital que
substitui o quadro físico de "equipamento disponível / em manutenção" da
sala de controle.

**[➜ Ver a página do projeto](https://vitorbraga88.github.io/quadro-disponibilidade-equipamentos/)**

![Prévia](assets/preview.png)

> Este repositório é uma versão **anonimizada** de um sistema em uso real.
> O backend (Google Apps Script) foi removido do código publicado — os
> arquivos aqui mostram a arquitetura e a implementação do front-end, mas
> o endpoint de dados foi substituído por um placeholder.

## O problema

Em plantas com muitos equipamentos redundantes, saber rapidamente "o que
está disponível agora" é informação operacional do dia a dia. Um quadro
físico atualizado à mão não escala, não tem histórico e não é visível para
quem não está na sala de controle.

## A solução

Um sistema web com:

- **Login de usuários** (`index.html` + `auth.js`), validado contra uma
  planilha na nuvem;
- **Cadastro de equipamentos** (`cadastro.html`);
- **Registro de entrada/saída de status** (`entrada.html`);
- **Painel de status consolidado** (`status.html`), atualizado em tempo
  real a partir da mesma fonte de dados.

Toda a persistência é feita via **Google Apps Script**, publicado como Web
App — ou seja, a "API" e o "banco de dados" rodam inteiramente na conta
Google do usuário, sem custo de hospedagem de backend.

## Stack

`HTML` · `CSS` · `JavaScript` · `Google Apps Script` · `Google Sheets`

## Estrutura

```
codigo/
├── index.html        # tela de login
├── cadastro.html      # cadastro de equipamentos
├── entrada.html        # registro de status
├── status.html          # painel consolidado
├── auth.js               # autenticação
├── common.js               # endpoint e utilidades compartilhadas
└── csv_update.html          # importação em lote via CSV
```

## Como adaptar para seu caso

1. Publique um Google Apps Script como Web App (Implantar → Nova
   implantação → Aplicativo da Web);
2. Cole a URL gerada no lugar do placeholder em `auth.js`, `common.js` e em
   cada página HTML (`const endpoint = "..."`);
3. Ajuste a planilha de origem para o schema de colunas que seu script
   espera.

---

Feito por [Vitor Braga](https://github.com/vitorbraga88).
