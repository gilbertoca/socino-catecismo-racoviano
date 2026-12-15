# socino-catecismo-racoviano

Tradução em português brasileiro de *The Racovian Catechism, with Notes and Illustrations* (Thomas Rees, Londres, 1818), em AsciiDoc.

## Estrutura

- `src/docs/asciidoc/livro-index.adoc` — documento principal.
- `src/docs/asciidoc/chapters/` — capítulos.
- `src/docs/asciidoc/themes/custom-theme.yml` — tema do PDF.
- `src/docs/original/` — texto extraído do PDF de referência.

## Compilação

```sh
mvn package
```

Os arquivos gerados ficam em `target/generated-docs/html` e `target/generated-docs/pdf`.

## Divisão da obra

| Capítulo | Páginas do PDF | Páginas impressas |
|---|---|---|
| Folha de Rosto | 5–6 | s/n |
| Nota sobre esta Tradução | — | — |
| Advertência | 7–13 | s/n |
| Votos do Parlamento | 14 | s/n |
| Sumário | 15–16 | s/n |
| Introdução Histórica | 17–108 | i–xcii |
| Prefácio, de Wissowatius e Stegman | 111–124 | xcv–cviii |
| Seção I — Das Sagradas Escrituras | 125–143 | 1–19 |
| Seção II — Acerca do Caminho da Salvação | 144–148 | 20–24 |
| Seção III — Do Conhecimento de Deus | 149–174 | 25–50 |
| Seção IV — Do Conhecimento de Cristo | 175–291 | 51–167 |
| Seção V — Do Ofício Profético de Cristo | 292–472 | 168–348 |
| Seção VI — Do Ofício Sacerdotal de Cristo | 473–483 | 349–359 |
| Seção VII — Do Ofício Régio de Cristo | 484–492 | 360–368 |
| Seção VIII — Da Igreja de Cristo | 493–508 | 369–384 |
| Índice de Textos Citados e Ilustrados | 509–519 | 385–395 |
| Índice Geral | 520–528 | 396–404 |

## Texto de referência

O arquivo `src/docs/original/The-Racovian-catechism-translated-from-latin-Thomas Rees(1818).txt` foi extraído com `pdftotext -layout` da digitalização de Princeton (Internet Archive, `racoviancatechis00unse`, 2019), cujo OCR é sensivelmente melhor que o da digitalização usada no PDF de trabalho (Internet Archive, `racoviancatechis00rees`).

As páginas do txt seguem a paginação do PDF de trabalho:

- páginas 1–4: guardas e ex-libris, texto da digitalização de trabalho;
- páginas 5–532: a página *N* do PDF de trabalho corresponde à página *N + 2* da digitalização de Princeton, que tem cinco páginas de abertura a mais.

Cada página é separada por um caractere de quebra de página (`\f`), de modo que `texto.split('\f')[N-1]` devolve a página *N* do PDF. O texto conserva as cabeças correntes e a divisão de linhas do original; restam ruídos de OCR, sobretudo em nomes próprios e passagens latinas, que devem ser conferidos na imagem da página.
