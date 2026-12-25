# Padrão de Nomenclatura — Arquivos Escaneados

Diretriz para nomear qualquer arquivo escaneado salvo na pasta `scans_Titulo-do-Livro/` de cada livro, garantindo organização cronológica e identificação imediata do conteúdo.

## Padrão

```
AAAA-MM-DD_Titulo-do-Livro
```

## Exemplo

```
2026-08-17_Os-Inovadores
```

## Regras

1. **Data primeiro, no formato ISO** — ano com 4 dígitos, mês e dia com 2 dígitos cada (`AAAA-MM-DD`). Isso garante que os arquivos fiquem em ordem cronológica automaticamente, sem precisar ordenar por data de criação.
2. **Underscore (`_`) separando a data do título.**
3. **Hífen (`-`) separando as palavras do título** — nunca espaço.
4. **Palavras do título com inicial maiúscula**, menos artigos e preposições no meio do título (`de`, `da`, `do`, `a`, `ao`, `para`). A primeira palavra e o início de um subtítulo são sempre maiúsculos. Use o mesmo título da pasta do livro.
5. **Sem acentos e sem caracteres especiais** no título (ç, ã, á, ç viram c, a, a, etc.).
6. **Extensão do arquivo sempre no final**, conforme o formato original do escaneamento (`.pdf`, `.jpg`, `.png`).

## Quando houver mais de um arquivo para o mesmo livro no mesmo dia

Adicione um sufixo de parte antes da extensão:

```
2026-08-17_Os-Inovadores_Parte-1.pdf
2026-08-17_Os-Inovadores_Parte-2.pdf
```

## Quando o título tiver mais de uma palavra ou nome próprio

Mantenha o padrão de hífen entre todas as palavras, sem exceção:

```
2026-08-18_A-Marca-da-Vitoria.pdf
2026-08-19_Sonho-Grande.pdf
2026-08-20_As-Leis-da-Natureza-Humana.pdf
```

## Resumo rápido

| Elemento | Formato | Exemplo |
|---|---|---|
| Data | `AAAA-MM-DD` | `2026-08-17` |
| Separador data/título | `_` | `_` |
| Palavras do título | `Hifen-entre-Palavras`, igual ao da pasta | `Os-Inovadores` |
| Parte (se houver) | `_Parte-N` | `_Parte-2` |
| Extensão | conforme o scanner | `.pdf`, `.jpg` |
