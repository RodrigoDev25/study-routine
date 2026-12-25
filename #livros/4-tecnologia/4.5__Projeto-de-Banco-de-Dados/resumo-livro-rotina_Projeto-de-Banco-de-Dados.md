# Projeto de Banco de Dados — Resumo e Rotina de Estudo

## Sobre o livro

**Autor:** Carlos Alberto Heuser.  
**Ano de publicação original:** primeira edição em 1998; o livro já passou por diversas edições (a mais recente é a 7ª, revisada e reorganizada, publicada pela Bookman/Grupo A). A estrutura de seis capítulos de conteúdo usada abaixo corresponde à organização consolidada do livro (presente pelo menos da 5ª à 6ª edição); a 7ª edição redistribuiu parte dos assuntos entre capítulos para deixar os objetivos de cada um mais claros, então confira o sumário do seu exemplar antes de começar, especialmente se for a edição mais nova.  
**Edição usada neste plano:** estrutura consolidada até a 6ª edição (Bookman). Confira o sumário do seu exemplar.  
**Categoria temática:** Tecnologia.  
**Tipo e dificuldade:** técnico e prático, com exercícios; intermediária

O livro ensina a sair da descrição de um negócio e chegar às tabelas de um banco de dados, e também a fazer o caminho inverso. Não ensina SQL nem um SGBD específico.

## Estrutura do livro

1. **Conceitos básicos de banco de dados** — o que é um BD, um SGBD, um modelo de dados; a distinção entre modelo conceitual e modelo lógico; visão geral do processo de projeto de banco de dados.
2. **A abordagem Entidade-Relacionamento** — conceitos de entidade, atributo e relacionamento; notação gráfica de Peter Chen; extensões semânticas do modelo (generalização/especialização, entidade associativa).
3. **Construção de modelos ER** — o processo de modelagem propriamente dito, heurísticas práticas para decidir "isso é entidade, atributo ou relacionamento?", critérios para escolher entre entidade relacionada e especialização, e notações alternativas (incluindo uma leitura da UML sob a ótica ER).
4. **Introdução ao modelo relacional** — o conhecimento mínimo do modelo relacional (tabelas, chaves primárias e estrangeiras) necessário para acompanhar o restante do livro, sem cobrir SQL ou implementação em SGBD.
5. **Transformações entre modelos: projeto lógico e engenharia reversa relacional** — o mapeamento de um modelo ER para um modelo relacional (como representar entidades, relacionamentos 1:1, 1:N e N:N, generalização/especialização em tabelas), e o caminho inverso: extrair um modelo ER a partir de um esquema relacional existente.
6. **Engenharia reversa de arquivos e normalização** — regras para transformar descrições de arquivos convencionais (sistemas legados, sem SGBD relacional) em um modelo de dados relacional, com base na normalização (1ª a 4ª forma normal, tratada aqui como ferramenta prática de diagnóstico, não como teoria exaustiva).
7. **Soluções dos exercícios** — não é conteúdo novo, mas um capítulo extenso (mais de 40 páginas) com resolução comentada de boa parte dos exercícios do livro, incluindo estudos de caso completos.

## Por que este livro, por que esta rotina

Este é um livro fundamentalmente prático: seu valor não está em memorizar definições, mas em conseguir aplicar heurísticas de modelagem a situações concretas — e é exatamente isso que os mais de 60 exercícios do livro (muitos resolvidos no Capítulo 7) testam. Por isso a rotina abaixo trata cada bloco como um ciclo de "entender o conceito → tentar modelar um cenário de memória → comparar com a solução do livro", em vez de apenas ler e resumir. Os capítulos 2, 3 e 5 recebem duas sessões cada porque envolvem decisões de modelagem com múltiplas alternativas plausíveis (por exemplo, "isso deveria ser uma entidade separada ou um atributo?"), e esse tipo de julgamento só se consolida com prática repetida, não com uma única leitura.

## Rotina de estudo proposta

### Bloco 1 — Capítulo 1: Conceitos básicos de banco de dados (1 sessão)
- **Foco de leitura:** definições de banco de dados, SGBD, modelo de dados; a distinção entre modelo conceitual e modelo lógico; visão geral das etapas do projeto de banco de dados.
- **Pergunta-guia:** "Explique de memória, sem olhar o livro, a diferença entre modelo conceitual e modelo lógico, e dê um exemplo do mesmo dado representado nos dois níveis."
- **Ponto de atenção:** tratar "modelo de dados" como sinônimo de "modelo lógico" — modelo de dados é o conceito mais geral (conjunto de conceitos para descrever dados); o modelo ER e o modelo relacional são dois modelos de dados distintos, usados em etapas diferentes.

### Bloco 2 — Capítulo 2: A Abordagem Entidade-Relacionamento (2 sessões)
**Sessão 2.1 — Entidade, atributo e relacionamento**
- **Foco:** conceitos básicos de entidade, atributo (simples, composto, multivalorado) e relacionamento; notação gráfica de Chen; cardinalidade.
- **Pergunta-guia:** "Escolha um cenário simples do seu dia a dia (uma biblioteca, uma locadora) e desenhe de memória um diagrama ER com pelo menos duas entidades, um relacionamento e suas cardinalidades."
- **Ponto de atenção:** confundir cardinalidade mínima com cardinalidade máxima — "um cliente pode ter zero ou muitos pedidos" mistura as duas informações; o livro trata isso como dois números distintos que respondem perguntas diferentes.

**Sessão 2.2 — Generalização/especialização e entidade associativa**
- **Foco:** extensões semânticas do ER — generalização/especialização (exclusiva e compartilhada) e entidade associativa.
- **Pergunta-guia:** "Explique de memória a diferença entre especialização exclusiva e compartilhada, e dê um exemplo de cada um usando entidades diferentes das do livro."
- **Ponto de atenção:** achar que toda hierarquia "tipo de X" precisa virar generalização/especialização — o Capítulo 3 vai justamente ensinar critérios para decidir quando isso vale a pena versus quando um atributo simples resolve.

### Bloco 3 — Capítulo 3: Construção de Modelos ER (2 sessões)
**Sessão 3.1 — Processo de modelagem e heurísticas**
- **Foco:** o processo de construção de um modelo ER a partir de uma descrição textual de requisitos; heurísticas para decidir se algo é entidade, atributo ou relacionamento.
- **Pergunta-guia:** "Pegue uma descrição de negócio qualquer (duas ou três frases) e, de memória, aplique as heurísticas do livro para decidir o que vira entidade e o que vira atributo — depois confira contra o texto do capítulo."
- **Ponto de atenção:** tratar as heurísticas como regras rígidas e automáticas — o próprio livro as apresenta como guias sujeitos a exceção; a mesma informação pode ser modelada de mais de uma forma válida dependendo do contexto de uso.

**Sessão 3.2 — Critérios de escolha e notações alternativas**
- **Foco:** critérios para decidir entre entidade relacionada e especialização; notações alternativas ao Chen, incluindo a leitura da UML sob a ótica ER.
- **Pergunta-guia:** "Reconstrua de memória o critério do livro para decidir quando usar uma entidade relacionada versus quando usar uma especialização — em que situação cada uma comunica melhor a semântica do domínio?"
- **Ponto de atenção:** achar que a notação usada (Chen vs. UML vs. outras) muda o que o modelo representa — a notação é só uma forma de desenhar; o critério de modelagem correto independe de qual notação você usa depois.

### Bloco 4 — Capítulo 4: Introdução ao Modelo Relacional (1 sessão)
- **Foco:** o conhecimento mínimo de modelo relacional necessário para o resto do livro — tabelas, chaves primárias e estrangeiras, integridade referencial.
- **Pergunta-guia:** "Explique de memória o que é uma chave estrangeira e por que ela é o mecanismo que 'implementa' um relacionamento do modelo ER dentro do modelo relacional."
- **Ponto de atenção:** se você já conhece SQL na prática, não pule este capítulo achando que é redundante — ele fixa o vocabulário exato (chave primária vs. chave candidata, por exemplo) que os Capítulos 5 e 6 vão usar com precisão.

### Bloco 5 — Capítulo 5: Projeto Lógico e Engenharia Reversa Relacional (2 sessões)
**Sessão 5.1 — Mapeamento de ER para relacional**
- **Foco:** regras para transformar entidades, relacionamentos 1:1, 1:N e N:N, e generalização/especialização em tabelas relacionais.
- **Pergunta-guia:** "Pegue o diagrama ER que você desenhou no Bloco 2 e, de memória, transforme-o em um conjunto de tabelas relacionais com chaves primárias e estrangeiras — depois confira contra as regras do capítulo."
- **Ponto de atenção:** tratar todo relacionamento N:N da mesma forma que um 1:N — um relacionamento N:N sempre exige uma tabela associativa própria, enquanto um 1:N normalmente é resolvido só com uma chave estrangeira na entidade do lado N.

**Sessão 5.2 — Engenharia reversa de banco de dados relacional**
- **Foco:** o caminho inverso — extrair um modelo ER a partir de um esquema relacional já existente.
- **Pergunta-guia:** "Pegue as tabelas que você criou na Sessão 5.1 e, de memória, tente reconstruir o diagrama ER original só olhando para as tabelas e chaves estrangeiras — quais informações se perderam na tradução?"
- **Ponto de atenção:** achar que engenharia reversa é só "desfazer" o mapeamento direto de forma mecânica — o livro mostra que informação semântica (por exemplo, cardinalidade mínima) muitas vezes se perde no esquema relacional e precisa ser inferida ou reconfirmada com quem conhece o negócio.

### Bloco 6 — Capítulo 6: Engenharia Reversa de Arquivos e Normalização (2 sessões)
**Sessão 6.1 — Normalização (1ª a 4ª forma normal)**
- **Foco:** as formas normais como o livro as apresenta — não como teoria exaustiva, mas como ferramenta prática de diagnóstico de um esquema mal projetado.
- **Pergunta-guia:** "Explique de memória a diferença entre uma dependência parcial (que a 2ª forma normal elimina) e uma dependência transitiva (que a 3ª forma normal elimina), com um exemplo de tabela mal projetada para cada caso."
- **Ponto de atenção:** achar que normalizar ao máximo é sempre desejável — o próprio processo de engenharia reversa do capítulo usa a normalização como diagnóstico, não como meta absoluta; desnormalização consciente por desempenho é uma decisão de projeto lógico, não um erro.

**Sessão 6.2 — Regras de engenharia reversa de arquivos convencionais**
- **Foco:** transformar descrições de arquivos de sistemas legados (por exemplo, registros COBOL com campos repetidos) em um modelo de dados relacional, usando a normalização como base das regras.
- **Pergunta-guia:** "Pegue a descrição de um arquivo com um campo que se repete (uma lista de itens dentro de um mesmo registro) e explique de memória por que isso viola a 1ª forma normal, e como você resolveria isso no modelo relacional."
- **Ponto de atenção:** subestimar a dificuldade de arquivos legados que misturam múltiplas entidades em um único registro — a engenharia reversa de arquivos exige primeiro reconhecer essa mistura, e só depois aplicar as formas normais para separá-la.

## Marcos de revisão espaçada

- **Antes de iniciar o Bloco 3 (Construção de Modelos ER):** revise o Bloco 2 completo — as heurísticas de construção só fazem sentido se os conceitos de entidade, atributo, relacionamento e especialização estiverem frescos.
- **Antes de iniciar o Bloco 5 (Projeto Lógico):** revise os Blocos 2, 3 e 4 juntos — o mapeamento ER→relacional depende diretamente do modelo ER construído nos blocos anteriores e do vocabulário relacional do Bloco 4.
- **Antes de iniciar o Bloco 6 (Engenharia Reversa de Arquivos):** revise o Bloco 5 por completo — a normalização deste bloco é apresentada como ferramenta de diagnóstico para o mesmo tipo de problema de mapeamento visto no Bloco 5, só que no sentido inverso.
- **Ao final do Bloco 6:** separe uma sessão extra (sem ler conteúdo novo) para resolver, de memória e sem consultar o gabarito primeiro, dois ou três exercícios do Capítulo 7 que cubram um cenário completo de ponta a ponta — desde a descrição textual até o esquema relacional final. Isso testa a integração de todos os blocos anteriores, que é o verdadeiro objetivo do livro.

## Tese central (leia só depois de terminar o livro)

O livro cobre duas etapas centrais do projeto de um banco de dados: a **modelagem conceitual**, usando a abordagem entidade-relacionamento (ER) na notação original de Peter Chen, e o **projeto lógico**, que transforma esse modelo conceitual em um modelo relacional implementável em um SGBD. Diferente de livros de fundamentos de banco de dados mais amplos (como Silberschatz ou Elmasri/Navathe), Heuser não tenta cobrir SQL, arquitetura interna de SGBDs ou transações — o livro é deliberadamente estreito e profundo em um único problema: como ir de um conjunto de requisitos de informação até um esquema relacional bem projetado, e como fazer o caminho inverso (engenharia reversa) quando você herda um sistema legado sem documentação.

Um traço particular do livro é a discussão de **engenharia reversa**: a maioria dos livros de banco de dados assume que você está projetando do zero, mas Heuser dedica capítulos inteiros a extrair um modelo conceitual a partir de um esquema relacional existente ou até de descrições de arquivos convencionais (por exemplo, registros COBOL de sistemas legados), usando a normalização como ferramenta de diagnóstico nesse processo inverso. O livro foi concebido para não exigir conhecimento prévio de banco de dados nem de engenharia de software, o que o torna adequado tanto para uma primeira disciplina de graduação quanto para autoestudo por profissionais de TI.
