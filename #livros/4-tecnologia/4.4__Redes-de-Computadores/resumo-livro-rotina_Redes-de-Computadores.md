# Redes de Computadores — Resumo e Rotina de Estudo

## Sobre o livro

**Autor:** Andrew S. Tanenbaum (edições 1ª a 4ª); a partir da 5ª edição em coautoria com David J. Wetherall, e na 6ª edição com Nick Feamster e David J. Wetherall.  
**Ano de publicação original:** primeira edição original em 1981; a tradução mais difundida no Brasil circula em três versões relevantes hoje: 4ª edição (2003), 5ª edição (2011) e 6ª edição (2021, Pearson/Grupo A). A estrutura de capítulos usada abaixo corresponde à 5ª/6ª edição, que reorganizou o livro em torno do modelo de camadas de baixo para cima de forma mais linear que a 4ª. Se você estiver com a 4ª edição, a divisão de capítulos é parecida mas a numeração de subtópicos difere — confira o sumário do seu exemplar.  
**Edição usada neste plano:** estrutura da 5ª e da 6ª edição. Confira o sumário do seu exemplar.  
**Categoria temática:** Tecnologia.  
**Tipo e dificuldade:** técnico; avançada

O livro explica como dois computadores conseguem trocar dados, do sinal físico às aplicações. Cada capítulo trata de uma camada desse caminho.

## Estrutura do livro

1. **Introdução** — usos de redes de computadores, hardware de rede (LAN, MAN, WAN, redes sem fio), software de rede (hierarquia de protocolos, modelos de referência OSI e TCP/IP), exemplos de redes reais e padronização.
2. **Camada Física** — base teórica da transmissão de dados, meios de transmissão guiados e sem fio, modulação digital, multiplexação, a rede telefônica pública e redes celulares.
3. **Camada de Enlace de Dados** — enquadramento, controle de erros (detecção e correção), controle de fluxo, protocolos de janela deslizante (parada e espera, go-back-n, repetição seletiva).
4. **Subcamada de Controle de Acesso ao Meio (MAC)** — problema de alocação de canal, protocolos de acesso múltiplo (ALOHA, CSMA/CD), Ethernet, LANs sem fio (802.11/Wi-Fi), comutação em nível de enlace (switches, pontes, VLANs).
5. **Camada de Rede** — algoritmos de roteamento (vetor de distância, estado de enlace), controle de congestionamento, qualidade de serviço, endereçamento IP (IPv4, sub-redes, IPv6), protocolos de interconexão.
6. **Camada de Transporte** — o serviço de transporte, elementos de protocolos de transporte, UDP, TCP (estabelecimento/encerramento de conexão, controle de fluxo, controle de congestionamento), desempenho.
7. **Camada de Aplicação** — DNS, correio eletrônico, a Web (HTTP), streaming de áudio e vídeo, redes de distribuição de conteúdo (CDNs).
8. **Segurança de Redes** — criptografia (simétrica, assimétrica, funções hash), protocolos de autenticação, segurança de comunicação (IPsec, TLS/SSL), segurança de e-mail e Web, vulnerabilidades e ataques práticos.
9. **Lista de leitura e bibliografia** — retrospectiva anotada por capítulo, com indicações de leitura complementar.

## Por que este livro, por que esta rotina

Este livro segue o modelo em camadas de forma muito rígida: cada capítulo assume que você domina a camada anterior, porque a camada de rede usa serviços da camada de enlace, a camada de transporte usa serviços da camada de rede, e assim por diante — pular a ordem quebra a lógica do argumento. Por isso a rotina é estritamente sequencial, com revisão espaçada concentrada nas transições entre camadas, que são os pontos onde o livro exige que você conecte conceitos de capítulos diferentes (por exemplo: por que o TCP não pode confiar que a camada de rede entregue pacotes em ordem). Os capítulos com muitos protocolos e algoritmos concorrentes entre si (3, 4, 5, 6 e 8) recebem duas sessões cada, porque memorizar de forma isolada "qual protocolo faz o quê" sem prática de recuperação ativa é a principal causa de confusão relatada por quem estuda este livro.

## Rotina de estudo proposta

### Bloco 1 — Capítulo 1: Introdução (1 sessão)
- **Foco de leitura:** usos de redes, hardware (LAN/MAN/WAN, redes sem fio), hierarquia de protocolos, modelos de referência OSI e TCP/IP.
- **Pergunta-guia:** "Desenhe de memória as camadas do modelo OSI e do modelo TCP/IP lado a lado, indicando onde elas não se correspondem exatamente."
- **Ponto de atenção:** tratar OSI e TCP/IP como equivalentes camada a camada — o TCP/IP não tem uma camada de sessão/apresentação separada, e essa diferença é uma pegadinha clássica.

### Bloco 2 — Capítulo 2: Camada Física (1 sessão)
- **Foco:** base teórica da transmissão (Nyquist, Shannon), meios guiados e sem fio, modulação, multiplexação (FDM, TDM, CDM).
- **Pergunta-guia:** "Explique de memória a diferença entre o limite de Nyquist e o limite de Shannon: um deles depende de ruído e o outro não — qual, e por quê isso importa?"
- **Ponto de atenção:** achar que "mais largura de banda" sempre significa "mais taxa de dados possível" sem considerar ruído — os dois teoremas respondem perguntas diferentes.

### Bloco 3 — Capítulo 3: Camada de Enlace de Dados (2 sessões)
**Sessão 3.1 — Enquadramento e controle de erros**
- **Foco:** técnicas de enquadramento, detecção de erros (paridade, checksums, CRC), códigos de correção de erros.
- **Pergunta-guia:** "Explique de memória como o CRC detecta erros de rajada e por que ele é preferido a um simples bit de paridade em enlaces reais."
- **Ponto de atenção:** confundir detecção de erro com correção de erro — CRC detecta, não corrige; a correção exige redundância adicional (códigos de Hamming, por exemplo).

**Sessão 3.2 — Controle de fluxo e protocolos de janela deslizante**
- **Foco:** parada e espera, go-back-n, repetição seletiva, o papel do tamanho da janela no desempenho.
- **Pergunta-guia:** "Reconstrua de memória um cenário onde go-back-n desperdiça mais banda que repetição seletiva, explicando exatamente o que cada protocolo retransmite após um erro."
- **Ponto de atenção:** achar que janela maior é sempre melhor — janelas grandes demais para o produto banda-atraso do enlace não trazem ganho e complicam buffers.

### Bloco 4 — Capítulo 4: Subcamada de Controle de Acesso ao Meio (2 sessões)
**Sessão 4.1 — Alocação de canal e protocolos de acesso múltiplo**
- **Foco:** ALOHA puro e fatiado, protocolos CSMA (persistente, não persistente, CSMA/CD), Ethernet clássica.
- **Pergunta-guia:** "Explique de memória por que CSMA/CD funciona bem em Ethernet cabeada mas não pode ser usado da mesma forma em redes sem fio."
- **Ponto de atenção:** achar que Wi-Fi usa CSMA/CD — na verdade usa CSMA/CA (evitar colisão, não detectar), justamente porque detectar colisão via rádio é inviável.

**Sessão 4.2 — LANs sem fio e comutação**
- **Foco:** arquitetura 802.11, o problema do terminal escondido, switches e pontes, VLANs.
- **Pergunta-guia:** "Reconstrua de memória o problema do terminal escondido em Wi-Fi e como RTS/CTS tenta resolvê-lo."
- **Ponto de atenção:** confundir switch (opera no enlace, aprende endereços MAC) com roteador (opera na rede, usa endereços IP) — o livro é enfático nessa distinção porque ela reaparece no Bloco 5.

### Bloco 5 — Capítulo 5: Camada de Rede (2 sessões)
**Sessão 5.1 — Algoritmos de roteamento e congestionamento**
- **Foco:** vetor de distância, estado de enlace, roteamento hierárquico, controle de congestionamento.
- **Pergunta-guia:** "Compare de memória vetor de distância e estado de enlace: qual informação cada roteador precisa trocar, e qual dos dois converge mais rápido após uma falha de enlace?"
- **Ponto de atenção:** achar que controle de congestionamento é responsabilidade só da camada de transporte — a camada de rede também participa (por exemplo, com descarte de pacotes e sinalização).

**Sessão 5.2 — Endereçamento IP e interconexão**
- **Foco:** IPv4, sub-redes e máscaras, CIDR, IPv6, NAT.
- **Pergunta-guia:** "Pegue um endereço IP com máscara de sub-rede à sua escolha e calcule de memória o endereço de rede, o de broadcast e a faixa de hosts válidos."
- **Ponto de atenção:** tratar NAT como parte "natural" do IP — é uma solução de contorno para a escassez de endereços IPv4, com efeitos colaterais (quebra conexões ponta a ponta) que o IPv6 tenta eliminar.

### Bloco 6 — Capítulo 6: Camada de Transporte (2 sessões)
**Sessão 6.1 — UDP, TCP e estabelecimento de conexão**
- **Foco:** o serviço de transporte, UDP, three-way handshake do TCP, controle de fluxo via janela.
- **Pergunta-guia:** "Explique de memória por que o TCP usa um handshake de três vias em vez de dois, e o que pode dar errado com apenas dois."
- **Ponto de atenção:** achar que UDP é "TCP sem confiabilidade" apenas — UDP também não tem controle de fluxo nem de congestionamento, o que muda completamente os casos de uso certos para cada um.

**Sessão 6.2 — Controle de congestionamento e desempenho do TCP**
- **Foco:** partida lenta (slow start), prevenção de congestionamento, algoritmos de retransmissão, variantes modernas do TCP.
- **Pergunta-guia:** "Reconstrua de memória o gráfico de evolução da janela de congestionamento do TCP ao longo de um slow start seguido de uma perda de pacote."
- **Ponto de atenção:** achar que perda de pacote sempre significa congestionamento — em enlaces sem fio, perda por erro de rádio é comum e o TCP clássico reage a ela como se fosse congestionamento, prejudicando o desempenho.

### Bloco 7 — Capítulo 7: Camada de Aplicação (1-2 sessões)
- **Foco:** DNS (hierarquia, resolução de nomes), correio eletrônico (SMTP, formatos), a Web (HTTP, cache), streaming e CDNs.
- **Pergunta-guia:** "Explique de memória o caminho completo de uma consulta DNS recursiva, desde o seu navegador até a resposta final, indicando quais servidores são consultados em que ordem."
- **Ponto de atenção:** confundir HTTP com HTML ou com o próprio conteúdo da Web — HTTP é o protocolo de transporte de aplicação, agnóstico ao tipo de conteúdo transportado.

### Bloco 8 — Capítulo 8: Segurança de Redes (2 sessões)
**Sessão 8.1 — Criptografia e autenticação**
- **Foco:** criptografia simétrica e assimétrica, funções hash, assinaturas digitais, protocolos de autenticação.
- **Pergunta-guia:** "Explique de memória por que sistemas reais (como o TLS) combinam criptografia assimétrica e simétrica em vez de usar só uma delas."
- **Ponto de atenção:** achar que criptografia assimétrica é "mais segura" e por isso deveria substituir a simétrica em tudo — na prática ela é usada só para a troca inicial de chave porque é computacionalmente muito mais cara.

**Sessão 8.2 — Segurança de comunicação e vulnerabilidades práticas**
- **Foco:** IPsec, TLS/SSL, segurança de e-mail e Web, ataques comuns (DoS, spoofing, man-in-the-middle) e defesas.
- **Pergunta-guia:** "Reconstrua de memória, camada por camada, onde o TLS se encaixa na pilha de protocolos e o que ele protege que o IP e o TCP sozinhos não protegem."
- **Ponto de atenção:** achar que HTTPS elimina todo risco de segurança de uma conexão — ele protege confidencialidade e integridade do tráfego, mas não protege contra vulnerabilidades na aplicação nas duas pontas (por exemplo, injeção de código no servidor).

## Marcos de revisão espaçada

- **Antes de iniciar o Bloco 4 (MAC):** revise o Bloco 3 (Enlace de Dados) — a subcamada MAC é parte da camada de enlace; sem o enquadramento e controle de erros frescos, os protocolos de acesso ao meio perdem contexto.
- **Antes de iniciar o Bloco 5 (Rede):** revise Blocos 3 e 4 por completo — a diferença entre comutação (switch, camada de enlace) e roteamento (roteador, camada de rede) é a base de todo o Bloco 5.
- **Antes de iniciar o Bloco 6 (Transporte):** revise o Bloco 5 (Rede) — entender que a camada de rede não garante entrega nem ordem é o que justifica cada mecanismo do TCP.
- **Antes de iniciar o Bloco 7 (Aplicação):** revise o Bloco 6 (Transporte) — a escolha entre TCP e UDP para cada aplicação (DNS usa UDP, HTTP usa TCP, por exemplo) só faz sentido com as propriedades do Bloco 6 frescas.
- **Antes de iniciar o Bloco 8 (Segurança):** revise Blocos 5, 6 e 7 juntos — segurança de rede é transversal às camadas; separe uma sessão extra só para reler suas anotações-síntese desses três blocos antes de começar o conteúdo novo.

## Tese central (leia só depois de terminar o livro)

O livro é o texto de referência mais adotado mundialmente para a disciplina de Redes de Computadores em cursos de graduação em Computação e Engenharia. Sua tese central é organizar a complexidade das redes por meio do **modelo em camadas**: cada camada resolve um problema específico (transmitir bits, entregar quadros num enlace, rotear pacotes entre redes, garantir entrega confiável fim a fim, prover serviços às aplicações) e expõe uma interface simples para a camada acima, escondendo os detalhes de implementação da camada abaixo. O livro constrói o argumento "de baixo para cima": começa na camada física (como transmitir bits sobre um meio físico), sobe para o enlace de dados e controle de acesso ao meio (como organizar bits em quadros e compartilhar um meio entre múltiplos transmissores), depois rede (como encaminhar pacotes entre redes distintas), transporte (como oferecer comunicação confiável fim a fim sobre uma rede não confiável) e aplicação (os protocolos que os programas realmente usam — HTTP, DNS, e-mail). O capítulo de segurança, tratado à parte, atravessa todas as camadas anteriores e nas edições mais recentes (a partir da revisão de Herbert Bos na 6ª edição) foi reformulado para dar peso equivalente a ataques e defesas práticas, não só a criptografia.

Tanenbaum é conhecido por ilustrar cada conceito com exemplos de redes reais (Ethernet, Wi-Fi, Internet, redes celulares) em vez de ficar apenas no nível de protocolo abstrato — isso torna o livro denso em detalhes técnicos concretos (formatos de cabeçalho, algoritmos específicos, números de porta), o que exige uma rotina de leitura com muita recuperação ativa, e não apenas leitura corrida.
