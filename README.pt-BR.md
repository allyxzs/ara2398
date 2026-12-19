# ARA 2398 — Guia de Bairros · Mapas da cidade

![Logo](assets/logo.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Introdução guiada, um passo por vez.

## O que faz

Mapas da cidade representam locais e conexões por símbolos.

Desenhe um mapa de quarteirão com legenda e seta norte.

## Capturas e demonstração

![Screenshot](assets/screen.png)

![Demo](assets/demo.gif)

Capturas reais são geradas pelo [workflow de testes](https://github.com/allyxzs/ara2398/actions).

## Executar localmente

Abra index.html em um navegador moderno. Não exige build, conta ou chave de API.

## Privacidade e limites

Conteúdo educativo curado, não é LLM nem mapa ao vivo. Idioma e notas ficam no navegador quando suportado. Ilustrativo, não substitui avaliação técnica de engenharia, acessibilidade ou planejamento.

## Testes

```sh
pip install playwright pillow
python -m playwright install chromium
python test.py
```

ARA 23xx · allyxzs
