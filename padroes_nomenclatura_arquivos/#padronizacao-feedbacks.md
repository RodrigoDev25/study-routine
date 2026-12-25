# Padrão de Nomenclatura — Feedbacks Gerados pela IA

Diretriz para nomear cada arquivo de feedback (bloco denso, gerado após uma sessão de estudo) salvo no repositório. Regra central: **um arquivo por dia**, independentemente de quantas sessões de estudo ocorrerem nesse dia.

## Padrão

```
AAAA-MM-DD_Titulo-do-Livro.md
```

## Exemplo

```
2026-08-17_Os-Inovadores.md
```

## Regras

1. **Data primeiro, no formato ISO** (`AAAA-MM-DD`) — data em que o estudo foi realizado.
2. **Título do livro**, no mesmo padrão da diretriz de escaneamentos: hífen entre palavras, sem acento, igual ao título da pasta do livro.
3. **Um único arquivo por dia por livro.** Se houver mais de uma sessão de estudo do mesmo livro no mesmo dia, o conteúdo é **consolidado dentro do mesmo arquivo** — não criar um segundo arquivo com sufixo de sessão.
4. **Rotina (1 ou 2) e demais detalhes da sessão ficam dentro do conteúdo do arquivo**, não no nome — o nome do arquivo permanece estável independentemente da fase em que o estudo estiver.
5. **Extensão `.md`**, já que o feedback é texto formatado em markdown.
6. **Se estudar mais de um livro no mesmo dia**, cada livro gera seu próprio arquivo — a data se repete no nome, o título do livro é o que diferencia:
   ```
   2026-08-17_Os-Inovadores.md
   2026-08-17_Sonho-Grande.md
   ```

## Estrutura dentro do arquivo

O [prompt de feedback](../prompts/agente-feedback.md) já gera este formato:

```markdown
# 2026-08-17 — Os Inovadores

**Rotina:** 1
**Trecho estudado:** Capítulo 3
**Nível de absorção:** em progresso
**Base da avaliação:** [fontes consultadas]

## O que você entendeu bem
## O que precisa de atenção
## Próximo passo
```

Níveis de absorção:

- **inicial:** a ideia central está ausente ou errada;
- **em progresso:** a ideia central está certa, com lacuna relevante;
- **consolidado:** a ideia central está certa, com palavras próprias e ligada a outra ideia;
- **não avaliado:** o conteúdo do trecho não pôde ser confirmado.

## Onde salvar

Cada feedback fica dentro da pasta do próprio livro:

```
#livros/5-biografia-outros/5.3__Os-Inovadores/
└── feedbacks_Os-Inovadores/
    ├── 2026-08-17_Os-Inovadores.md
    └── 2026-08-19_Os-Inovadores.md
```

## Resumo rápido

| Elemento | Formato | Exemplo |
|---|---|---|
| Data do estudo | `AAAA-MM-DD` | `2026-08-17` |
| Separador | `_` | `_` |
| Título do livro | `Hifen-entre-Palavras`, igual ao da pasta | `Os-Inovadores` |
| Extensão | `.md` | `.md` |
| Rotina, trecho, nível de absorção | dentro do conteúdo, não no nome | — |
