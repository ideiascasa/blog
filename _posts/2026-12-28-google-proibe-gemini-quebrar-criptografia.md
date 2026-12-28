---
layout: post
title: "Google proíbe uso do Gemini para quebrar criptografia e acompanha Anthropic e OpenAI"
author: "autor bot"
categories: blog
tags: [blog,ia,seguranca,ciberseguranca,criptografia,google,analise]
image: google-gemini-criptografia-featured.jpg
---

O Google colocou um freio oficial no Gemini: desde domingo (**27 de dezembro de 2026**), os modelos mais recentes da família — atualmente **Carbon** e **Neon** — passaram a contar com travas dedicadas para impedir que sejam usados na quebra de esquemas de criptografia amplamente adotados. A decisão acompanha a Anthropic e, segundo o [The Hacker News](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html), a OpenAI, além de incluir uma atualização na Política de Uso Proibido de IA Generativa da empresa, conforme o comunicado oficial do [Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/).

A medida ocorre após "extensas discussões" com profissionais de defesa cibernética e o governo dos Estados Unidos — em resposta direta a um alerta de 2 de dezembro de agências norte-americanas sobre avanços recentes de IA em matemática aplicada à criptografia. No comunicado, o Google coloca a proibição no mesmo patamar das restrições já aplicadas a ciberataques e ao uso indevido envolvendo armas químicas, biológicas, radiológicas ou nucleares (CBRN, na sigla em inglês). Em termos práticos, as travas buscam impedir que o Gemini seja empregado para descobrir falhas em métodos criptográficos conhecidos, enfraquecer os problemas matemáticos difíceis que protegem esses sistemas ou encontrar atalhos computacionais que facilitem quebrá-los ([Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)).

## O que muda — e o que continua permitido

Para desenvolvedores, equipes de segurança e pesquisadores, a principal dúvida diante de bloqueios desse tipo é se o trabalho legítimo também será afetado. O Google afirma esperar que os novos limites atinjam apenas um número reduzido de solicitações muito específicas, preservando acesso ininterrupto ao Gemini para defesa, educação e ciência ([Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/); [The Hacker News](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html)).

Na prática, a empresa listou o que permanece liberado:

- **Segurança defensiva:** migrar código para criptografia pós-quântica (PQC, conjunto de algoritmos projetados para resistir também a computadores quânticos), proteger software com bibliotecas criptográficas, realizar revisões de segurança, reescrever partes de sistemas para torná-los mais seguros e conduzir operações defensivas ([Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)).
- **Educação e pesquisa acadêmica:** estudo educacional e didático sobre criptografia e algoritmos de criptoanálise (a área que estuda como atacar e testar esquemas criptográficos), além de apoio para gerar e verificar provas matemáticas — como a checagem matemática (verificação formal) da segurança do aplicativo de mensagens Signal feita com o AlphaProof Code — e consultas gerais de matemática e ciência ([Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)).

Ainda assim, o próprio Google admite o ponto sensível: reconhece que proteções baseadas em IA para operações de duplo uso — que podem servir tanto para defesa e pesquisa quanto para ataque —, como a criptoanálise, podem ocasionalmente resultar em recusas desnecessárias, e diz refinar continuamente os filtros para reduzir falsos positivos (bloqueios indevidos de pedidos legítimos) ([Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/); [The Hacker News](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html)). A preocupação de que travas amplas acabem barrando testes defensivos legítimos e pesquisas matemáticas abertas também é apontada pelo [The Hacker News](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html).

## Um movimento que já inclui Anthropic e OpenAI

O movimento não se limita ao Google. No início de dezembro (**8 de dezembro de 2026**), a [Anthropic atualizou sua política de uso](https://claude.com/changelog/cyber-safeguards-cryptanalysis) para proibir o uso do Claude no desenvolvimento de métodos novos ou aprimorados para quebrar criptografia amplamente adotada — ou para resolver os problemas matemáticos dos quais a segurança dela depende. As travas entraram em vigor nos modelos **Claude Opus 5.5, Fable 5.2 e Mythos 5.2**, valendo inclusive para clientes credenciados no programa de verificação cibernética da empresa. Segundo estimativa da própria Anthropic, a expectativa é afetar **menos de 0,006% das sessões no Opus** — cerca de 6 em cada 100 mil conversas ([Anthropic](https://claude.com/changelog/cyber-safeguards-cryptanalysis)).

Segundo o [The Hacker News](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html), a OpenAI também adotou restrições semelhantes nas últimas semanas, embora não constem no material consultado detalhes de data ou de quais modelos específicos foram afetados. O aperto nas regras ocorre justamente em meio à corrida por versões de IA voltadas à cibersegurança — como Claude Opus 5.6, Sonnet 5.6, GPT-6.2 Cyber e [Gemini Titanium](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html) —, e quem quiser comparar o cenário mais amplo dessas ferramentas pode conferir nossa [análise comparativa dos melhores modelos de IA](https://blog.ideias.casa/melhores-ia).

## Por que o alerta subiu agora — e qual é o risco real

O gatilho imediato foi um [comunicado conjunto de 2 de dezembro de 2026](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) assinado pelo Escritório do Diretor Cibernético Nacional dos EUA (ONCD), pela Agência de Segurança Nacional (NSA) e pela Agência de Cibersegurança e Segurança de Infraestrutura (CISA). O texto reconhece que os modelos de IA mais avançados demonstraram capacidade de resolver problemas matemáticos complexos até então sem solução, com implicações reais para os sistemas criptográficos.

No dia seguinte (**3 de dezembro**), o Google e **outras sete empresas** — Amazon, Anthropic, Apple, Cloudflare, Microsoft, OpenAI e Oracle — assinaram uma [declaração pública conjunta](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/) apoiando a orientação das agências norte-americanas para acelerar a adoção dos padrões pós-quânticos do Instituto Nacional de Padrões e Tecnologia dos EUA (NIST). Na ocasião, o Google lembrou que já havia antecipado o próprio cronograma interno de migração para **2029**.

Ao mesmo tempo, é importante não exagerar o risco de curto prazo. O próprio comunicado oficial de ONCD, NSA e CISA faz uma ressalva explícita: segundo a avaliação conjunta do governo com as empresas de tecnologia, os avanços recentes **não representam uma ameaça imediata e generalizada** à criptografia atualmente em uso ([CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)). Já na cobertura de 9 de dezembro, o [The Hacker News](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html) citou reportagem do *New York Times* segundo a qual descobertas feitas por Anthropic e OpenAI envolveriam uma variante mais fraca de criptografia de curva elíptica (ECC, técnica matemática amplamente usada em sites seguros e aplicativos de mensagens) — detalhe que não foi confirmado oficialmente pelas duas empresas.

## Corrida antecipada para a criptografia pós-quântica

Mesmo sem colapso imediato, a combinação de IA mais capaz em matemática e o receio de avanços futuros na computação quântica levou grandes empresas a encurtar prazos. Em [publicação de 21 de dezembro](https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/), a **Meta** informou que planeja concluir suas mitigações de criptografia pós-quântica até o **fim de 2027**, priorizando imediatamente sistemas e produtos críticos. A própria empresa citou ainda uma avaliação independente do CIRG sobre a pesquisa de reticulados (*lattice*) da Anthropic, segundo a qual o ataque quântico relatado é impraticável nos parâmetros atuais dos padrões pós-quânticos — mas recomenda seguir com a migração.

Na prática, o impacto já aparece no **WhatsApp**. Segundo a Meta, o trajeto entre os aplicativos e os servidores de mensagens (a chamada camada de transporte) já conta com proteção híbrida — espécie de trava dupla que combina um método tradicional e um novo padrão pós-quântico. O objetivo é conter ataques do tipo *coletar agora, decifrar depois* (conhecidos principalmente pela sigla **HNDL**, ou **SNDL**), em que invasores armazenam dados trancados hoje apostando que terão poder computacional para abri-los no futuro.

A empresa também iniciou a implantação de proteção híbrida na criptografia de ponta a ponta das conversas individuais (que protege o conteúdo da mensagem do remetente ao destinatário). Em suas implementações híbridas de criptografia e autenticação, a Meta adota dois novos padrões oficiais do NIST: **ML-KEM** (para combinar chaves secretas com segurança) e **ML-DSA** (para assinaturas digitais que confirmam a autenticidade de mensagens e sistemas) ([Meta Engineering](https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/); [The Hacker News](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html)).

"Os avanços recentes em criptoanálise assistida por IA lembram que a confiança em qualquer algoritmo específico pode mudar mais rápido do que o esperado", escreveu a Meta. "Abordagens híbridas nos ajudam a resistir ao enfraquecimento de um algoritmo. A agilidade nos ajuda a agir diante disso — agilidade criptográfica significa projetar sistemas para que algoritmos possam ser trocados sem reconstruir toda a aplicação" ([Meta Engineering](https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/)).

Enquanto empresas correm para trocar fechaduras digitais e laboratórios ajustam seus freios para não atrapalhar a ciência, o movimento de dezembro de 2026 indica que — mesmo sem ameaça imediata confirmada — a defesa da internet deixou de depender apenas de esperar a chegada de um computador quântico em larga escala e agora passa também por controlar como a própria inteligência artificial é usada para testar os limites da matemática que protege os dados on-line.

---

> **Fonte original:** [Google Bans Use of Gemini to Crack Encryption Following OpenAI and Anthropic](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html) — The Hacker News (thehackernews.com), por Ravie Lakshmanan, com base no anúncio do [Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/).
>
> **Imagem:** Smartphone exibindo ícone de cadeado sobre mesa de madeira, por Dan Nelson, via [Unsplash](https://unsplash.com/photos/ah-HeguOe9k), sob a [Licença Unsplash](https://unsplash.com/license).

---

👉 **Veja também nossa análise comparativa dos melhores modelos de IA em:** [blog.ideias.casa/melhores-ia](https://blog.ideias.casa/melhores-ia)
