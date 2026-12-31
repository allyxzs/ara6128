# ⚽ ARA 6128 · Guia · Jogos ao Ar Livre

[![CI](https://github.com/allyxzs/ara6128/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6128/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6128/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6128/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6128/)

## Sobre
Agent local-first e trilíngue de lazer para **Jogos ao Ar Livre** no papel de **Guia**. **Função:** Regras de jogos clássicos de rua e parque. Orientações amigáveis, boas práticas e perguntas frequentes.

- ⚽ Regras de jogos clássicos de rua e parque
- ⚽ Jogos ao Ar Livre: comece simples, depois adicione equipamentos e distância
- ⚽ Registre o que funcionou e revise o dia depois
- ⚽ Separe água, protetor solar, sombra e um kit básico de primeiros socorros

## Print
![ARA 6128 screenshot](docs/screenshot.png)

## Demonstração
![ARA 6128 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador — dados de viagem, localização, fotos e família nunca saem deste aparelho.

## Privacidade e limites
Privado por desenho: dados de viagem, localização, fotos e família nunca saem deste aparelho. Sem contas e sem rastreamento — tudo fica salvo só no seu navegador (localStorage). Ferramenta educativa de lazer: confira sempre previsões oficiais de tempo e maré, regras do parque e orientações de segurança antes de ir, e respeite as regras locais e a natureza.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara6128.cr` with specs in `spec/ara6128_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
