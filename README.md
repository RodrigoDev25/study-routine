# Study-Routine

Sistema pessoal de estudo focado, baseado no método mais antigo que existe: livro físico, papel e caneta. Sem vídeo-aulas, sem resumos prontos. Apenas leitura ativa, anotação manual e, ao final de cada sessão, feedback gerado por IA a partir do que foi escrito.

O repositório funciona como diário de estudos e arquivo de evidências. Cada página anotada é escaneada, cada sessão gera um resumo, e cada resumo se transforma em um feedback que aponta lacunas de compreensão e sugere próximos passos.

## Objetivo

- Desenvolver uma mentalidade focada, unindo o universo da tecnologia ao dos negócios, os dois lados que sustentam a atuação como desenvolvedor e empreendedor.
- Substituir o consumo passivo de conteúdo por leitura ativa com registro em papel.
- Criar um histórico rastreável do progresso em cada livro (o que foi lido, quando e com que nível de absorção).
- Usar uma IA como corretor e interlocutor crítico do que foi escrito à mão, não como fonte do conteúdo, apenas como avaliador do aprendizado.
- Manter o processo simples o suficiente para não se tornar um obstáculo à própria leitura.

## Como funciona

1. **Leitura no papel.** O livro é lido fisicamente, sem atalhos digitais.
2. **Anotação manual.** Durante ou logo após a leitura, o trecho estudado é resumido à mão, com as próprias palavras, nunca copiado do livro.
3. **Escaneamento.** A página escrita é fotografada ou escaneada e salva no diretório do livro correspondente.
4. **Envio para a IA.** O conteúdo escrito é transcrito e enviado a uma IA, por meio dos [prompts](#prompts) do repositório, que avalia a clareza, a profundidade e a consistência do que foi entendido.
5. **Feedback registrado.** O retorno da IA é salvo como arquivo de feedback, junto ao restante do histórico daquele livro.

Esse ciclo se repete a cada sessão, por livro, formando um histórico contínuo de evolução.

## Estrutura de diretórios

Os livros são organizados por categoria temática. Cada categoria recebe um número e cada livro dentro dela um índice sequencial (1.1, 1.2, e assim por diante), o que preserva a ordem de leitura pretendida dentro do tema.

```
rotina-de-estudos/
├── #livros/
│   ├── 1-estrategia-inovacao/
│   ├── 2-lideranca-relacoes/
│   ├── 3-financas/
│   ├── 4-tecnologia/
│   └── 5-biografia-outros/
├── padroes/
│   ├── #padronizacao-feedbacks.md
│   └── #padronizacao-scans.md
├── prompts/
│   ├── prompt-nova-analise.md
│   └── prompt-resumo_livro-e-rotina.md
└── README.md
```

### Exemplo de estrutura para um livro

Cada livro segue sempre o mesmo padrão interno, independentemente da categoria:

```
1-estrategia-inovacao/
└── 1.1__Titulo-Do-Livro/
    ├── resumo-livro-rotina_Titulo-Do-Livro.md
    ├── scans_Titulo-Do-Livro/
    │   └── AAAA-MM-DD_Titulo-Do-Livro.pdf
    └── feedbacks_Titulo-Do-Livro/
        └── AAAA-MM-DD_Titulo-Do-Livro.md
```

| Item | Conteúdo |
|---|---|
| `resumo-livro-rotina_*.md` | Visão geral do livro e da rotina de estudo planejada para ele. |
| `scans_*/` | Páginas escritas à mão, escaneadas, uma por sessão (ou por parte, quando necessário). |
| `feedbacks_*/` | Avaliações geradas pela IA a partir do conteúdo escrito, um arquivo por dia de estudo. |

## Padronização de nomes

Para manter o histórico ordenável cronologicamente e legível sem a necessidade de abrir cada arquivo, escaneamentos e feedbacks seguem convenções fixas de nomenclatura, documentadas em [`padroes/`](./padroes):

| Tipo | Padrão | Exemplo |
|---|---|---|
| Escaneamento | `AAAA-MM-DD_Titulo-Do-Livro.ext` | `2026-08-17_Titulo-Do-Livro.pdf` |
| Feedback | `AAAA-MM-DD_Titulo-Do-Livro.md` | `2026-08-17_Titulo-Do-Livro.md` |

Regras completas:
- [`padroes/#padronizacao-scans.md`](./padroes/#padronizacao-scans.md)
- [`padroes/#padronizacao-feedbacks.md`](./padroes/#padronizacao-feedbacks.md)

Regra central em ambos os casos: data no formato ISO primeiro, um arquivo de feedback por dia por livro (mesmo com múltiplas sessões), e título do livro em Title Case, sem acentos, com hífen entre as palavras.

## Prompts

O diretório [`prompts/`](./prompts) reúne os prompts usados para padronizar a interação com a IA:

- `prompt-resumo_livro-e-rotina.md`: usado para gerar o resumo inicial do livro e da rotina de estudo planejada.
- `prompt-nova-analise.md`: usado a cada sessão, para transformar o conteúdo escrito à mão em uma nova análise ou feedback.

## Princípios

- Sem atalhos digitais na leitura. Livro físico, papel e caneta. A IA entra apenas na etapa de feedback.
- Um arquivo de feedback por dia, por livro, independentemente de quantas sessões ocorrerem.
- Nomenclatura cronológica em tudo o que é escaneado ou gerado, para que o histórico se organize por conta própria.

## Lista de Livros Concluidos

- 