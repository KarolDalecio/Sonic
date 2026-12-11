# Sonic Me Diga

Uma releitura de um meme de Sonic e Knuckles através de três estilos de arte digital, utilizando Java Swing e Java 2D.

> É Hunter Hunter, Hunter xis Hunter, Hunter equis Hunter, Hunter versus Hunter ou Hunter vezes Hunter?

![Preview dos três estilos](preview.png)

## Sobre o projeto

A aplicação utiliza uma imagem em pontilhismo incorporada ao código-fonte em Base64 como matriz visual. A partir dela, o Java produz uma versão em ASCII colorido e outra com granulação, preservando a composição da cena.

## Funcionalidades

- ASCII colorido com caracteres monoespaçados e intensidade variável.
- Pontilhismo como imagem matriz.
- Granulação procedural com semente pseudoaleatória fixa.
- Alternância de estilos pelo teclado.
- Interface gráfica redimensionável e cache das imagens renderizadas.
- Exportação PNG pela interface ou pelo terminal.
- Sem bibliotecas externas, Maven, Gradle ou FFmpeg.

## Como executar

Utilize um JDK instalado (Java 21 recomendado).

```bash
javac SonicMeDiga.java
java SonicMeDiga
```

## Controles

| Tecla | Ação |
| --- | --- |
| `1` | ASCII colorido |
| `2` | Pontilhismo (estilo inicial) |
| `3` | Grãos de areia |
| `S` | Salvar imagem em PNG |

## Exportação pelo terminal

```bash
java SonicMeDiga --export-png --style ascii --output sonic-ascii.png
java SonicMeDiga --export-png --style dots --output sonic-dots.png
java SonicMeDiga --export-png --style sand --output sonic-sand.png
```

Para personalizar a resolução:

```bash
java SonicMeDiga --export-png --style dots --width 1920 --output sonic-dots.png
```

A altura é calculada automaticamente para preservar as proporções. A largura padrão é 1244 pixels.

## Tecnologias

Java · Swing · Java 2D · BufferedImage · ImageIO · Base64

## Estrutura

```text
SonicMeDiga/
├── SonicMeDiga.java
├── README.md
├── preview.png
└── .gitignore
```

## Créditos

Projeto artístico e educacional de fã, inspirado no meme Sonic Me Diga. Sonic e Knuckles pertencem à SEGA; Hunter × Hunter é obra de Yoshihiro Togashi
