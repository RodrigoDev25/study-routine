# Study-Routine

Sistema pessoal de estudo focado, baseado no método mais antigo que existe: livro físico, papel e caneta. Sem vídeo-aulas, sem resumos prontos. Apenas leitura ativa, anotação manual e, ao final de cada sessão, feedback gerado por IA a partir do que foi escrito. Antes da leitura, a IA também monta o plano de estudo do livro e um livreto impresso para acompanhar as sessões.

O repositório funciona como diário de estudos e arquivo de evidências. Cada página anotada é escaneada, cada sessão gera um resumo, e cada resumo se transforma em um feedback que aponta lacunas de compreensão e sugere próximos passos.

## Objetivo

- Desenvolver uma mentalidade focada, unindo o universo da tecnologia ao dos negócios, os dois lados que sustentam a atuação como desenvolvedor e empreendedor.
- Substituir o consumo passivo de conteúdo por leitura ativa com registro em papel.
- Criar um histórico rastreável do progresso em cada livro (o que foi lido, quando e com que nível de absorção).
- Usar uma IA para planejar o estudo e como interlocutor crítico do que foi escrito à mão, nunca como substituta da leitura.
- Manter o processo simples o suficiente para não se tornar um obstáculo à própria leitura.

## Como funciona

**Antes de começar um livro ou uma área**

1. **Plano de estudo.** A IA pesquisa o livro e gera o plano, com sessões, perguntas-guia, pontos de atenção e revisões espaçadas.
2. **Livreto.** A partir dos planos, a IA gera um PDF em A4 na horizontal, para imprimir frente e verso, dobrar ao meio e grampear. Ele fica ao lado do livro durante a leitura.

**A cada sessão**

1. **Leitura no papel.** O livro é lido fisicamente, sem atalhos digitais.
2. **Anotação manual.** Durante ou logo após a leitura, o trecho estudado é resumido à mão, com as próprias palavras, nunca copiado do livro.
3. **Escaneamento.** A página escrita é fotografada ou escaneada e salva no diretório do livro correspondente.
4. **Envio para a IA.** A página escaneada é enviada a uma IA com o [prompt de feedback](#prompts) e o plano do livro. Ela avalia a clareza, a profundidade e a consistência do que foi entendido.
5. **Feedback registrado.** O retorno da IA é salvo como arquivo de feedback, junto ao restante do histórico daquele livro.

O ciclo da sessão se repete por livro, formando um histórico contínuo de evolução.

## Estrutura de diretórios

Os livros são organizados por categoria temática. Cada categoria recebe um número e cada livro dentro dela um índice sequencial (1.1, 1.2, e assim por diante), o que preserva a ordem de leitura pretendida dentro do tema.

```
study-routine/
├── #livros/
│   ├── 1-estrategia-inovacao/
│   ├── 2-lideranca-relacoes/
│   ├── 3-financas/
│   ├── 4-tecnologia/
│   └── 5-biografia-outros/
├── padroes_nomenclatura_arquivos/
│   ├── #padronizacao-feedbacks.md
│   └── #padronizacao-scans.md
├── prompts/
│   ├── agente-feedback.md
│   └── agente-gerador-livreto.md
├── Lista-de-Livros.pdf
└── README.md
```

### Exemplo de estrutura para um livro

Cada livro segue sempre o mesmo padrão interno, independentemente da categoria:

```
1-estrategia-inovacao/
├── livreto_1-estrategia-inovacao.pdf
└── 1.1__Titulo-do-Livro/
    ├── resumo-livro-rotina_Titulo-do-Livro.md
    ├── scans_Titulo-do-Livro/
    │   └── AAAA-MM-DD_Titulo-do-Livro.pdf
    └── feedbacks_Titulo-do-Livro/
        └── AAAA-MM-DD_Titulo-do-Livro.md
```

| Item | Conteúdo |
|---|---|
| `resumo-livro-rotina_*.md` | Plano de estudo: visão geral do livro, sessões e revisões espaçadas. |
| `livreto_*.pdf` | Livreto da área para impressão, já na ordem de encadernação. |
| `scans_*/` | Páginas escritas à mão, escaneadas, uma por sessão (ou por parte, quando necessário). |
| `feedbacks_*/` | Avaliações geradas pela IA a partir do conteúdo escrito, um arquivo por dia de estudo. |

### Sessões e blocos

- **Sessão:** uma sentada de estudo. Tem foco, pergunta-guia e ponto de atenção.
- **Bloco:** um trecho do livro que pode levar mais de uma sessão. Quando é dividido, as sessões recebem o número do bloco (2.1, 2.2).

Cada plano começa sem revelar a conclusão do autor. A seção "Tese central" fica no fim, para ler só depois de terminar o livro e comparar com as anotações.

## Padronização de nomes

Para manter o histórico ordenável cronologicamente e legível sem a necessidade de abrir cada arquivo, escaneamentos e feedbacks seguem convenções fixas de nomenclatura, documentadas em [`padroes_nomenclatura_arquivos/`](./padroes_nomenclatura_arquivos):

| Tipo | Padrão | Exemplo |
|---|---|---|
| Escaneamento | `AAAA-MM-DD_Titulo-do-Livro.ext` | `2026-08-17_Titulo-do-Livro.pdf` |
| Feedback | `AAAA-MM-DD_Titulo-do-Livro.md` | `2026-08-17_Titulo-do-Livro.md` |

Regras completas:
- [`#padronizacao-scans.md`](./padroes_nomenclatura_arquivos/%23padronizacao-scans.md)
- [`#padronizacao-feedbacks.md`](./padroes_nomenclatura_arquivos/%23padronizacao-feedbacks.md)

Regra central em ambos os casos: data no formato ISO primeiro, um arquivo de feedback por dia por livro (mesmo com múltiplas sessões), e título do livro com iniciais maiúsculas, menos em artigos e preposições no meio do título, sem acentos e com hífen entre as palavras (ex.: `As-Leis-da-Natureza-Humana`). Pastas e arquivos de um livro usam sempre o mesmo título.

## Prompts

O diretório [`prompts/`](./prompts) reúne os prompts usados para padronizar a interação com a IA:

| Prompt | Quando usar | O que enviar | O que gera |
|---|---|---|---|
| [`agente-gerador-livreto.md`](./prompts/agente-gerador-livreto.md) | Antes de começar um livro ou uma área | Nome do livro e edição, ou a pasta da área | Plano de estudo (`.md`) de cada livro que ainda não tem e livreto em PDF |
| [`agente-feedback.md`](./prompts/agente-feedback.md) | Ao final de cada sessão | Página escaneada e plano do livro | Feedback (`.md`) para o repositório e uma carta curta para o caderno |

Os dois precisam de uma IA com pesquisa na web. O gerador de livreto também precisa de execução de código para criar o PDF.

## Princípios

- Sem atalhos digitais na leitura. Livro físico, papel e caneta. A IA entra em dois momentos: no planejamento, antes da leitura, e no feedback, depois de cada sessão.
- Um arquivo de feedback por dia, por livro, independentemente de quantas sessões ocorrerem.
- Nomenclatura cronológica em tudo o que é escaneado ou gerado, para que o histórico se organize por conta própria.

## Lista de Livros Concluídos

Nenhum até o momento. A lista completa de leitura está em [`Lista-de-Livros.pdf`](./Lista-de-Livros.pdf).
