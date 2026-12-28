# 💫 ARA 5849 · Curador · Cometas e Asteroides

[![CI](https://github.com/allyxzs/ara5849/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5849/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5849/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5849/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5849/)

## Sobre
Agent local-first e trilíngue de céu noturno para **Cometas e Asteroides** no papel de **Curador**. **Função:** Registro de ocultações de estrelas por asteroides. Cure seleções com critérios, rankings pessoais e anotações locais.

- 💫 Registro de ocultações de estrelas por asteroides
- 💫 Cometas e Asteroides: classifique favoritos com seus próprios critérios
- 💫 Separe lanterna vermelha, roupa quente e sua checklist
- 💫 Registre o que viu e revise a sessão depois

## Print
![ARA 5849 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5849 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade, segurança e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Segurança do céu: nunca olhe direto para o Sol; observação solar apenas com filtro solar certificado. Ferramenta educativa, sem substituir previsões oficiais nem orientação de observatórios.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5849.cr` with specs in `spec/ara5849_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
