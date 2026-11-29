---
type: Decision
title: Cap. 52, nota do autor e dois marcadores em lote; diário em inglês, Providência e o Inquiridor (2026-11-27)
description: O que o lote dos três marcadores (* ... ) do cap. 52 resolveu (a Bíblia antes do diário, fórmulas de química pelo tipo, Mário e a época de Ornick) e o que o autor decidiu em seguida no chat (o diário de Kraviam é um caderno de laboratório em inglês que evolui para o ornickenho; a Bíblia em português era cartilha de português e Mário a reconhece como sinal de Providência; o Inquiridor da cicatriz buscou Kraviam antes de buscar Mário e é o único capaz de atravessar; leviantares não têm orelhas pontudas e só se distinguem pelo toque), com as âncoras de linha, o canon novo e o que fica para o autor decidir. Segunda rodada (2026-11-28): o autor editou o capítulo na `main` e deixou 22 marcadores; o que cada um perguntava, a resposta com a evidência, a reescrita local, o parecer do consultor teológico sobre o diálogo do Evangelho e as dúvidas que voltam ao autor.
tags: [decisao, cap-52, lote, segunda-rodada, consultor-teologico, gunad, biblia, diario, kraviam, ingles, ornickenho, providencia, gradacao, hino, inquiridor, leviantares, cronologia, a12]
timestamp: 2026-11-28T18:00:00-03:00
---

# Cap. 52: nota do autor e dois marcadores em lote; diário em inglês, Providência e o Inquiridor (2026-11-27)

> O autor pediu para tratar o `(* ... )` do cap. 52 antes da revisão detalhada. O capítulo tinha **três** marcadores (o plano do topo e duas perguntas na mesma frase da L13), e os três foram tratados no Livro, em commits separados. Em seguida o autor deu cinco rodadas de lore e direção no chat (diário em inglês e evolução da língua; Bíblia como cartilha de português e sinal de Providência; Inquiridor da cicatriz no diário; correção dos leviantares e o Inquiridor como único vetor; a gradação da Providência e o gatilho do hino), que viraram mais commits no Livro (ver a tabela), inclusive nos caps. 49 e 54, por autorização do autor. Por fim o autor respondeu à lista de pendências (cortes, correções, Vonos e a conta da época). Âncoras de linha: estado atual de `Livro 1/capitulo52.md`.

## Fechamento (2026-11-29, `/fechar-rodada 52`)

Aplicado no Livro em sete commits temáticos: `14086bc` (marcador L79), `b66a648` (diário, experimento, Casa do Grifo), `921c5cd` (diálogo com Gunad), `7c78b34` (estilo), `bd3ca1e` (cap. 50), `28990c7` (cap. 54) e `e8e9792` (duas sugestões do autor no PR #29). Os marcadores L25, L33 e L79 saíram. O cap. 52 não tem mais nenhum `(* ...)`.

| Cartão | Tema | Estado | Commit |
|---|---|---|---|
| 01 | glosas do inglês (L27, e depois da citação do L43) | aplicado. A segunda glosa foi para antes da reação de Mário, não depois de L45 (lá diria \"Mais abaixo\" de uma linha que já passou) | `b66a648` |
| 02 | aparição de Gunad no cap. 50 | aplicado e depois removido a pedido do autor (artificial, 29/11) | `bd3ca1e` e `9def30f`; removido em `a0bd5db` |
| 03 | reação de Mário ao experimento (chat, 29/11) | aplicado: L31 (o Inquiridor diz "experimento"), L35 (sai a tese e a "Auditoria"), L37 (reação à palavra) | `b66a648` |
| 04 | bloco "Nós pecadores" (chat: opção C, série de \"o quanto\" corrigida) | aplicado: cláusula sobre a Cruz; uma lista só | `921c5cd` |
| 05 | L143 (chat: confirmado) | aplicado: \"— E depois de enterrado?\" | `921c5cd` |
| 06 | \"o Cristo\" | **dúvida**, sem alteração | — |
| 07 | Pai e Filho | **dúvida**, sem alteração | — |
| 08 | dívida com Deus e culpa pelo irmão | **dúvida**, sem alteração | — |
| 09 | \"continuava aberta\": porta ou conta | manter | — |
| 10 | \"Esse ainda vai morrer\" (Revisar) | aplicado, com o parecer do consultor: \"da condenação eterna\" no lugar de \"ficar morto para sempre\", e \"Aquele que fora pregado vivia\" no lugar de \"Ele vivia\" | `921c5cd` |
| 11 | frase final da fala de Gunad (lição) | aplicado: a fala termina em \"Ninguém nesta corte...\" | `921c5cd` |
| 12 | frase da corda (L103) | aplicado: cortada | `921c5cd` |
| 13 | segunda tigela sem antecedente | aplicado | `7c78b34` |
| 14 | período longo sobre Kraviam | aplicado (quebrado em frases) | `b66a648` |
| 15 | período do barão | aplicado, com variante: \"ninguém da Mina\" (não \"ele\", que ficaria ambíguo) | `7c78b34` |
| 16 | falas de Gunad (revisar todas) | aplicado: L99 e L107 mais curtas e de rua | `921c5cd` |
| 17 a 21 | clichês, filtros, concordância | aplicado | `7c78b34` |
| 22 | câncer e blasfêmia | aplicado | `b66a648` |
| 23 | \"chamar a esse Alguém de\" | aplicado | `921c5cd` |
| 24 | \"Sua morte\", \"Sua cova\" | aplicado (a sugestão do PR, em minúscula, foi superada por esta decisão) | `921c5cd` |
| 25 | \"o hino pedia\" | aplicado | `921c5cd` |
| 26 | Gunad: junção das frases | superado pelo 05 | — |
| 27 | \"tive de\" e \"por anos\" | aplicado | `921c5cd` |
| 28 | narração entre travessões nas falas (L93, L123) | aplicado | `921c5cd` |
| 29 | \"a língua dos pais dele\" | aplicado | `b66a648` |
| 30 | última frase do parágrafo do diário | aplicado | `7c78b34` |
| 31 a 33 | símile de soco, abstração, anáfora | aplicado | `7c78b34` |
| 34 | Saramant | **dúvida**. A referência existe (caps. 22, 25, 33, 34 e 35): o texto fica \"como fez com Saramant\" | — |
| 35 | \"Providência.\" com ponto | aplicado | `7c78b34` |
| 36 | tags de Mário | aplicado em uma das três | `7c78b34` |
| 37 | \"dEle\" | manter (convenção do livro) | — |
| 38 | nota de canon em `vonos.md` | resolvida no canon: `89e811c` (decisão de 29/11) | `89e811c` |
| 39 | narração que Mário não poderia saber; Casa do Grifo; \"Primeiro Rei\" | aplicado: atribuição ao caderno (L51), \"Casa do Grifo, a regência gondoriana\" (L51, chat: opção a), Segregação \"sancionada\" por Genocydo. **Não aplicado:** \"fixar Primeiro Rei\" (ver dúvidas) | `b66a648`, `28990c7` |
| 40 | \"Benjamim\" no cap. 50 | aplicado: \"velho de púrpura\" | `bd3ca1e` |

**PR #29.** L117 e L119 aplicados como escritos pelo autor (`e8e9792`). L143: a sugestão (silêncio com dois-pontos) foi superada pela decisão 05, que o autor confirmou no chat. L145: a sugestão foi aplicada com três diferenças, todas pela decisão 10 e pelo parecer do consultor (\"da condenação eterna\", \"Aquele que fora pregado vivia\") e pela decisão 24 (\"Sua morte, Sua cova\").

**Cap. 54, L33.** A fala do rei sai da tese de Vonos e diz o que ele sabe do experimento. A narração \"O rei tentou...\" sai de dentro da fala, como no cap. 52. O termo \"Primeiro Rei\" fica como está (ver dúvidas).

**Dúvidas para o autor (sem alteração no texto):**
1. **Cartão 06, \"o Cristo\".** Sim, o título exige glosa. Recomendação: reservar o título para o L2 (\"o Ungido\").
2. **Cartão 07, Pai e Filho.** Consultor: a cláusula \"e Ele se deixou pregar\" resolve o lado do Filho, mas não o do Pai (Jo 10:18: \"esse mandamento recebi de meu Pai\"). Sugestão: \"por ordem e por amor de quem o enviou\". Isso mexe na cláusula que você escolheu (opção C) e no tema Pai e Filho, que o guardião e o consultor deixaram para você. Pai já aparece como vocativo no cap. 63 (L21).
3. **Cartão 08, dívida com Deus e culpa pelo irmão.** O autor da pergunta chegou à leitura certa (a culpa pelo irmão é a mesma objeção velada ao destino de Deus). Recomendação: manter.
4. **Cartão 34, Saramant.** A referência existe, então o texto fica como está. Basta confirmar.
5. **Cartão 39, \"fixar Primeiro Rei\".** O livro usa \"Antigo Rei\" oito vezes e \"Primeiro Rei\" uma (cap. 54). Não mudei nenhum dos dois. Se a intenção era \"Primeiro Rei\", é uma troca em cinco ou seis lugares.
6. **Reconhecimento do rapaz (cap. 52, L77).** Mário viu Gunad na avenida (cap. 50), mas na cela não o reconhece. O guardião apontou o risco. Uma frase de reconhecimento resolveria; não foi decidida.
7. **Consultor, fora da página:** \"Pecar é errar\" (L139) e \"escolheu não pecar\" (L137) são simplificações que ele sugere trocar (\"Errar é pouco...\"; \"sem pecado\", Hb 4:15). Não estão na página; ficam para a próxima rodada.

**Pendências adiadas:** nenhuma nova nesta rodada.

## Atualização (2026-11-29, comentários do PR #29)

O autor comentou 17 trechos no PR depois do fechamento. Aplicado no Livro em cinco commits (`2691c9f`, `d67f9aa`, `9def30f`, `cdc6e52`; o `e8e9792` era da rodada anterior).

- **Cap. 50, L29 (aparição de Gunad, `9def30f`).** "O único que não gritava" era falso: os que só pediam também não gritavam (L27). Mário repara no rapaz porque ele olha para Mário "como quem o media". **Removida depois, a pedido do autor (`a0bd5db`): ver a Atualização 2.**
- **Cap. 52, L27, L37, L39, L71, L101 (sugestões do autor, `2691c9f`).** Versões do autor, com "terra seca" no lugar de "pó vermelho" e "queimar a cidade" no lugar de "derrubar as muralhas".
- **Cap. 52, L53 (sugestão do autor com ressalva, `2691c9f`).** O antraz atingiu os envolvidos, tropas gondorianas incluídas. A Casa do Grifo liderava Gondor, não necessariamente lutava. Sai do texto a expressão que a punha como vítima.
- **Cap. 52, L55 (texto novo, `d67f9aa`).** Mário descobre, pelo diário, que o rei o queria blasfemando no cadafalso de Gerikhad, em troca da apoteose. Antes, achava que era pelos milagres ou pela fama de Souhma. **Canon novo:** o plano de blasfêmia chega a Mário no cap. 52. **Em reavaliação:** o autor perguntou se a revelação deve sair do cap. 52 (ver a Atualização 2).
- **Cap. 52, L113 (texto novo, `d67f9aa`; reescrito em `872ea8e`, ver a Atualização 2).** Depois da fala de Gunad sobre a aia, Mário lembra o juiz da oficina (cap. 44), que acusou Kate, e a oferta de levá-lo vivo ao Conselho sob a custódia da Coroa. Sabe agora que a mesma mão enforcou uma mulher, e a oferta continua de pé: Mário percebe que ainda a pesa. **Para o Garfo (`temas/esquema-l1.md`, "O embate diante do Conselho"):** a recusa diante dos conselheiros é uma escolha, feita com a oferta ainda pesando. A tentação precisa estar escrita antes dela.
- **Cap. 52, L147 (sugestão do autor, `2691c9f`).** A lista de pecados saiu (o autor autorizou). "Soberano e Todo-Poderoso" ficou como o autor escreveu, mas antecipa a soberania de Deus que a gradação da Providência reserva para o Garfo (`insights/l1-ato3-mario-reconhece-a-providencia-e-a-culpa-de-lucas.md`). Ver a dúvida abaixo.
- **Cap. 54, L33 e L37 (sugestões do autor, `cdc6e52`).** "Antigo Rei, um monarca homônimo morto há muito tempo": o termo "Primeiro Rei" sai. Ver `personagens/genocydo.md`.

**Dúvidas que continuam abertas:**
1. **Reconhecimento do rapaz (cap. 52, L87).** Superada: a aparição do cap. 50 saiu (`a0bd5db`), então não há mais o que reconhecer.
2. **"Soberano e Todo-Poderoso" (cap. 52, L147).** Antecipa a tese do Garfo. Se o autor quiser tirar, é uma troca de duas expressões.
3. **"Mataram-nO" (cap. 52, L147).** O livro usa "dEle" com E maiúsculo; a forma "nO" é outra convenção. Confirmar.
4. **Cartões 06, 07, 08 e 34** (ver as dúvidas acima): seguem como estavam.
5. **Sacerdotes da Metrópole (cap. 52, L101).** A resposta do autor é o Templo de Rifte (Nuh d'Teraghar, cap. 49); o texto ainda diz "os sacerdotes".

## Atualização 2 (2026-11-29, chat, depois do PR)

**Decidido pelo autor**

- **Cap. 50: sai a aparição de Gunad** (`a0bd5db` no Livro). O autor a achou artificial. O parágrafo sai e o capítulo volta ao que era, exceto o L73 ("velho de púrpura"), que fica. Gunad aparece pela primeira vez na cela do cap. 52. O reconhecimento do rapaz (cap. 52, L87) deixa de ser dúvida, e a ideia do inbox fica descartada.

- **Cap. 52, L113: o dilema da oferta de Nolan** (`872ea8e` no Livro). O autor definiu o peso da oferta como aceitar a ajuda de um assassino em troca de abrir caminho para que o Reino conheça a Deus, isto é, a proteção de Nolan para Mário pregar. É a tentação do insight `duas-vias-de-salvacao-ato-2.md`: o Estado oferece o púlpito, e a mentira está em prometer autonomia. Saem os dilemas "salvar os feridos" e "proteger Kate", que o Claude tinha sugerido. No livro, Nolan só ofereceu custódia (cap. 44); a licença para falar é dedução de Mário. A pergunta do autor, se isso contraria as reflexões do pecado de Mário, tem resposta não: o cap. 50 não tem reflexão sobre o pecado, e a do cap. 52 (L61 a L73) é testada, não contrariada, porque a tentação toca o Caco de Mário (a crença de que as ferramentas certas alcançam qualquer pessoa; `personagens/mario.md`). **Risco a olhar:** o fim do cap. 52 mostra o evangelho chegando a Gunad na cela, sem proteção nenhuma, e isso pode resolver o dilema cedo demais para o leitor (risco estrutural 4). O insight pede que o dilema continue real: recusar Nolan não deve significar que toda proteção política é infiel.

**Perguntas do autor, sem decisão ainda**

1. **Tirar a revelação da blasfêmia do diário (cap. 52, L53 e L55)?** Recomendação do Claude: sim. A revelação já está no cap. 54 (L49), dita pelo rei, com prazo e plateia ("Amanhã... cadafalso de Gerikhad... cinquenta mil homens"), que é a cena mais forte para o choque. No diário ela chega em resumo, e o cap. 52 já carrega a culpa sem fórmula e a Providência. Custo: sai a cláusula final do L53 ("em troca de arrancar do Souhma uma blasfêmia pública diante de todo o reino") e o parágrafo do L55 (texto do Claude); o cap. 54 ganha uma frase de reação de Mário depois do grito do rei, ligando ao boato de Gunad no cap. 52, L111 ("Benjamim quer o seu grito no Garfo do Herege"), que fica.

## Segunda rodada (2026-11-28): o autor editou o capítulo na `main` e deixou 22 marcadores

> Os PRs #28 (Livro) e #16 (storybible) foram mesclados em 2026-11-27. Depois disso o autor editou o cap. 52 direto no GitHub (sete commits "Atualizar o capitulo52.md", de 27 e 28/11: `6795318`, `0c6d44e`, `7b1b818`, `6242e11`, `071f794`, `b354ff5` e `ede8bd8`), reescreveu trechos e deixou **22 marcadores** `(* ... )` e pediu `/fechar-rodada 52`. Não houve `/revisar-proposta 52`, então a página de decisões não tem cartões do 52: as decisões vêm dos próprios marcadores, que o autor escreveu como perguntas, instruções e fatos. Cada marcador foi respondido com o livro e a storybible (evidência com âncora), e só entrou a correção local; o que depende de gosto ou de canon do autor ficou como **Dúvida**, com o marcador mantido no texto. Âncoras de linha: `Livro 1/capitulo52.md` como estava na `main` em `ede8bd8` (as linhas deslocam depois dos commits abaixo).

| Marcador (linha) | Pergunta ou nota do autor | Resposta, com a evidência | Resolução | Commit |
|---|---|---|---|---|
| L7 | "cantaria é um nome arcaico demais para Mario?" | Sim, para o POV de Mário (jurista de Goiânia). A palavra aparece em outros capítulos (39, que é POV de Mário, 42, 49, 51, 55, 57 e 60): é o caso da pendência #1 (léxico no POV), que cobre o livro inteiro. | "contra a parede da cela" | `0140cea` |
| L25 | O trecho em inglês é o que Mário lê, mas e os leitores que não leem inglês? Nota de rodapé? | Dúvida (abaixo, item 1). | Marcador mantido | n/a |
| L33 | "essas explicações depois dos trechos ajudam a dar uma elucidada neles" | Observação ligada ao L25 (as glosas depois dos trechos são a saída que já existe). Dúvida (abaixo, item 1). | Marcador mantido | n/a |
| L37 | Qual a reação de Mário ao ler o experimento? Perguntas que podem aparecer | Texto novo do Claude, a aprovar. Mário reage à frase entre aspas ("filho da Herança de Javé": quem a diz sabe a quem a Herança pertence, então os deuses daquele mundo conheciam Deus), à Escritura ausente ("de propósito?") e a quem iria buscar na Terra um homem educado na fé para pôr num trono, e fica com a pergunta pela fonte ("quem contara aquilo a Kraviam?"). Ficaram fora duas coisas da lista do autor: "ele próprio veio pelo mesmo desejo de Vonos?" (`conceitos/vonos.md`, L75, pede decisão do autor antes de o texto explorar a ligação entre o plano e o que Mário é) e a resposta à fonte (o cap. 54, L33, a dá pela boca do rei: "Vonos... Disse que Ornick precisava de um filho da Aliança"; dizer aqui que foi o Inquiridor contradiria isso). O consultor achou falso o dilema "por desígnio ou por descuido" (deuses rebeldes ocultam, não descuidam; 2Co 4:4), trocado por "de propósito". | Parágrafo novo na L37; a L39 passa a "O experimento, dizia o caderno, fracassara miseravelmente."; marcador removido | `b182f57` |
| L63 | "ele debateu legalidade e confrontou filósofos?" | Não como estava escrito. Nos caps. 24 a 45 Mário não debate com juízes (o único juiz, Nolan, fala e ele escuta: caps. 38 e 44) e a conversa com o filósofo Orval (cap. 41) é cordial, não confronto. O que há é o jurista que arma argumentos contra a dívida (caps. 36 e 37) e a conversa com Orval. | "armando argumentos de jurista contra a dívida e discutindo os deuses com um filósofo na Cidadela de Gus" | `0140cea` |
| L63 | "depois das correções essa afirmação sobre o credor ser o barão ainda se sustenta?" | Sim. Cap. 37, L39: "O credor já recebeu o pagamento. Se duvidam, peçam ao barão que abra o livro", e L41: "Mário percebeu que não saberia dizer a quem ela apontava". É a saída A de 2026-11-22 (erro de Mário, plantado no cap. 36, marcado no 37 e nomeado no 52, [Evangelho em Ornick](2026-11-22-evangelho-em-ornick-rodada-do-consultor-teologico.md)). | Sem mudança; marcador removido | `0140cea` |
| L67 | "teve esse linchamento?" | Teve, mas não dos artífices: a turba de escravos da Mina matou o barão e a família (cap. 37, L87 a L99; cap. 38, L25: "uma turba de escravos solta para degolar uma família"), com Mário presente. Os artífices de Gus só ameaçam queimar Nolan (cap. 45, L66), e Mário já não estava na marcenaria. | "os escravos da Mina que linchavam por rancor" | `0140cea` |
| L67 | "Mário sabe que o Rei vendeu o trono? E por que trono de poeira?" | Não sabe. A cessão do Reino é saber de Koda e de Nolan (cap. 48). Mário só ouve falar de um "acordo com o Trono" (cap. 47, L39) e vê Nolan e o rei falarem dos Clãs (cap. 50, L61 a L65). O que o diário lhe conta é a apoteose (L51). "Trono de poeira" não tinha referente no texto. | "Kraviam que se vendia por uma apoteose" | `0140cea` |
| L67 | "Mário sabe quem é Benjamim?" | Sabe o nome pelo diário (L51: "promessas sussurradas por Benjamim Cressadar"), antes desta linha. A checagem de coerência achou que "o veneno de Benjamim" não tinha referente para ele: o veneno em cena é o da aia (cap. 49), que Mário só ouve na fala de Gunad, depois, e que Nolan apenas suspeita ser de Benjamim. Fora do 52: o cap. 50, L73 já chama de "Benjamim" o velho que Mário só vê como "um velho de túnica púrpura" (L61); sugestão de uma linha, "o sorriso do velho de púrpura" (não tocado, dúvida 5). | "tão abomináveis aos olhos de Deus quanto as promessas de Benjamim" (era "o veneno"); marcador removido | `0140cea`, `ee31ccf` |
| L69 | "tem fuligem no rosto dele?" | Não. Cap. 50, L19: "poeira vermelha da serra" e "poeira pregada com suor pelo corpo todo". | "lavaram o pó vermelho de suas bochechas" | `0140cea` |
| L79 | Gunad só apareceu uma vez, como menção discreta? Deveria haver outra aparição antes? | Só uma vez: cap. 7, "Gunad não está" (L171 a L191). Dúvida estrutural (abaixo, item 2). | Marcador mantido; ideia no inbox | n/a |
| L87 | "Mário saberia nomear o Castelo de Quartzo?" | Não. No POV de Mário o castelo é "o castelo de quartzo", em minúsculas (cap. 1, L5; cap. 50, L37 e L51); o nome próprio vem de Nolan, de Kate e de Mathias (caps. 46, 48, 51, 53). O autor já tinha tirado o nome da L13. | "naquele castelo de quartzo" | `0140cea` |
| L107 | "Gunad não sabe que o pai é um traidor" | Fato do autor, e canon: Gunad só descobre a traição no L2 (`personagens/koda.md`); no cap. 7, Nolan confere que Gunad não está à mesa antes de falar com Koda. | A fala sai | `6e4a9c3` |
| L107 | "Nolan quer usar você para destronar o rei pela lei (* Gunad sabe disso?)" | Só como boato: Gunad abdicou antes de Mário chegar e vive nos becos (`personagens/gunad.md`). O enforcamento da aia ele pode ter visto ou ouvido (o bairro inteiro ouviu, cap. 49). | "Nos becos se diz que Nolan quer usar você para destronar o rei pela lei." | `6e4a9c3` |
| L107 | "Benjamim quer o seu grito no Garfo do Herege para completar o pacto das sombras (* Gunad sabe disso?)" | O pacto com Terbs é canon que nenhum personagem conhece no L1 (`conceitos/vonos.md`). Só cabe o boato do Garfo, sem "pacto das sombras". | "Dizem também que Benjamim quer o seu grito no Garfo do Herege." | `6e4a9c3` |
| L111 | "como Gunad sabe que a canção é sobre Deus se ele não entende a língua?" | Não pode saber. | Gunad pergunta "E o que ela diz?", e "Deus" entra na resposta de Mário | `6e4a9c3` |
| L117 | A menção a Deus diferente dos do Limbo pode vir aqui; o "a que preço" tem que vir mais natural | Lógica da cena: o "a que preço" só é pergunta natural de quem vive sob deuses que cobram (cap. 41, Orval: "tributo de sangue"; ficha de Gunad: "fé sem templo, sem dízimo"), e a distinção entre Deus e os deuses do Limbo é a resposta que "Perto de quem?" pede. Consultor: pediu o mínimo e preferiu a versão concreta à máxima; evitar "Ele os fez" (abre "e por que os deixa?", tese do Garfo) e "acima deles" (faz de Javé o mais forte). Não usei a "casa do Mestre da Moeda", que ele ofereceu: o autor tirou a apresentação do pai desta cena. | Mário: "Do Deus que fez a terra e o céu. Não é um dos deuses do Limbo: não mora em templo feito por mãos de homem e não precisa de nada que lhe deem." (At 17:24-25). Gunad: "Os deuses daqui também prometem ouvir quem chega perto, e mandam o templo cobrar: dízimo na porta, sangue para ser ouvido. Você fala de ir pela dor. A que preço?" Ponte em "Pecado": "Uma dívida, sim, mas não com o templo. Com o Criador de todas as coisas." | `bf41945` |
| L121 | "Acione o Consultor Teológico para avaliar a edição no diálogo entre Mário e Gunad, teológica e literariamente" | Feito: parecer do consultor teológico, resumido na seção seguinte. Veredito: a estrutura do evangelho é sólida (pecado como dívida, Fiador que paga, Ressurreição, "está escrito neste livro"); há imprecisões, dois erros ("não precisamos morrer"; "Não é. Aliás, é...") e dois pontos em que o tom escorrega para catecismo. | Marcador removido. Aplicadas só as correções de erro e de lógica (L127 e L145), em commit próprio e reversível; o resto, como dúvida (abaixo) | `bf41945`, `2b26f5b` |
| L149 | "Gunad viu o que tava escrito nela, para que possa concluir que não pode ler ela?" | Não tinha visto: só olhara a capa. | Gunad pega a Bíblia e vira duas folhas contra a luz antes de dizer que não lê a língua | `6e4a9c3` |
| L163 | "Por quê? Superstição?" (três batidas na porta) | Sem motivo no texto. | "bateu na porta" | `6e4a9c3` |
| L163 | "como Mário viu Gunad ir pelo corredor?" | Não via: a porta abre uma fresta, como na entrada. | "passou pela fresta"; a melodia descendo a escada, ouvida | `6e4a9c3` |
| L163 | "Essa frase de só responder ao que perguntou a ele ainda faz sentido?" | Faz: toda fala de Gunad é pergunta (L115, L125, L129, L133, L139) e Mário só responde, sem prometer nada. O atrito era "escolhera", que colide com as escolhas de palavra do diálogo novo ("O Filho", "mas talvez pudesse soar..."). | "Não preparara uma só palavra para convencê-lo" (ecoa o ensaio da Mina, cap. 36) | `6e4a9c3` |

Erros de digitação das edições do autor, corrigidos sem mudar palavra (`901222c`): espaço duplo na L13, "gasta.Ele" na L15, "sinda" na L35 e "Means" na frase em inglês da L43.

### O que as edições do autor mudaram no que este registro dizia

- **Providência (L27, L71 e fecho).** Saiu "A palavra veio inteira e não o consolou" (L27). Na L71 a palavra vem entre aspas ("Providência"), e o fecho, que dizia "voltou, e desta vez pesou", virou `A palavra do começo da noite voltou. "Providência".` A gradação segue como direção do autor: rótulo (L27), palavra que Mário não tenta usar e dispara o canto (L71), palavra nomeada no fecho, depois da pergunta que "chegara à cela antes dele".
- **Lore nova no diário (L43):** "The old Guenayer feed me and teach me" e "Ornick: the place. Also means giant." Ornick também significa "gigante" em ornickenho (glossário atualizado; o alcance fica para o L2).
- **Bíblia (L9 a L15):** "Em português." saiu da lombada (a língua só aparece na L13, "a Bíblia estava em português"); a nostalgia virou "Uma lembrança de uma Bíblia que ele tinha quando era criança"; "Só então se deu conta" no lugar de "O espanto veio depois, e veio frio"; Mário passa várias páginas para ter certeza de que lê certo; saiu "Castelo de Quartzo" da inferência ("naquela cela, num castelo em Ornick"); entrou "Ele também parecia um item estranho à paisagem de Ornick" (o diário).
- **Entrada de Gunad (L77 a L103):** saiu a apresentação do pai e dos porteiros ("Meu pai é Koda Deltëra, o Mestre da Moeda..."); Gunad diz só "Não sou. Meu nome é Gunad Deltëra." e, perguntado se veio a mando de Nolan ou do Rei (Mário hesita em usar "o nome verdadeiro do Rei, que acabara de aprender"), "Não. Vim por conta própria." Mário sabe agora que o nome verdadeiro do rei é Mark Kraviam, e prefere não o dizer. O Mestre da Moeda e a ligação com Koda ficam ao leitor (cap. 7, "Deltëra").
- **Rumor sobre Mário (L99):** "derrubar as muralhas como fez com Saramant"; a doença das crianças não é mais "tifo".
- **Falas de Gunad (L107, L111, L161):** "Pelo que conheço", "mensagem" no lugar de "verdade", "legitimar" no lugar de "carimbar", "esperei" no lugar de "demorei", "mas acho que sua mensagem é importante" no lugar de "forasteiro". O hino é "A música é um hino" (L113). "Gunad repetiu o sentido, embora não as palavras. Impressionantemente, na segunda passada já tinha fixado a melodia" (L157).
- **Diálogo do Evangelho (L123 a L145):** reescrito pelo autor (dívida com o Criador e a ira de Deus; Mário reflete e diz que sabia de cor mas teve de sentir na pele; "O Filho" com a ressalva dos deuses do Limbo; "Jesus. Significa Javé Salva"; a cruz como "estaca de madeira"; a ressurreição; "O Credor aceitou a oferta"). Avaliação do consultor teológico abaixo.

### Parecer do consultor teológico sobre o diálogo (L123 a L145), resumido

| Texto do autor | Avaliação | O que fiz |
|---|---|---|
| "Uma dívida com o Criador de todas as coisas, [...] ira dEle" | Correta (1Tm 1:15; Rm 1:18; Sl 49:7-9). Ressalva: "essa conta" cola a dívida com Deus à culpa pelo irmão (volta o risco das duas dívidas dos caps. 36 e 37) | Nada (dúvida 4c) |
| "Não é. Aliás, é para nós..." | Imprecisa e contraditória na primeira palavra; "natureza pecaminosa" é jargão; "escolheu não pecar" faz da impecabilidade um recorde de escolhas (ela vem de Quem Ele é, Rm 5:19) | "Para nós, é. [...] Mas não para Alguém que não deve nada" |
| "Pecar é errar. É isso?" | Correta e magra; falta o alvo trocado (Rm 1:25) | Nada (opcional) |
| "É o próprio Javé, que se encarnou" com "O Credor aceitou a oferta de Jesus" | Nome e encarnação certos (Mt 1:21; Jo 1:14); a combinação põe um só agente nos dois lados (risco de modalismo); "oferta aceita" soa a templo | "O Credor deu a dívida por paga, e Ele vivia" (Rm 4:25). Pai e Filho: dúvida 4b |
| "pregaram Jesus [...] rejeitando Sua mensagem" | Imprecisa: só o lado humano (Jo 3:19-20); sem o de Deus (Jo 10:18; Rm 8:32) a Cruz vira martírio e "a ira" fica sem sujeito; "mensagem" faz de Cristo um profeta | Nada (dúvida 4a) |
| "livrou os que aceitam o pagamento" | Tom sinérgico: a aceitação como condição | "todo aquele que vier a Ele" (Jo 6:37; Dort II.5), como no cap. 24, L85 |
| "Com a dívida paga, não precisamos morrer" | Erro (Hb 9:27); na véspera do Garfo soa promessa. A Ressurreição só estava implícita | "Esse ainda vai morrer, mas vai ressuscitar, como o próprio Filho" (1Co 15:20-23) |
| "recebendo a ira de Deus no nosso lugar" | Correta (Is 53:5-10; Rm 3:25) e cabe no registro, porque Mário a diz de si primeiro | Nada |

Literatura, segundo o consultor: Mário tem o jurista ("conta", "Credor"), mas responde além do que lhe perguntam; Gunad é escada de perguntas que ecoam Mário ("Pagou... com a vida?"), no formato de catecismo, e o músico só existe nos gestos (falta-lhe uma objeção). O bloco "Nós pecadores não lidamos bem quando alguém nos mostra..." é palestra (quatro "o quanto" em anáfora, psicologia, parada onde a frase devia ser a mais curta); o silêncio de Gunad basta. Muletas: "Aliás," e "Digo," (saíram com as correções), "refletiu por um tempo", "sentir na pele", "Continuava atento, ouvindo. Mário continuou." Ritmo: a L145 junta quatro ideias no clímax, com a garganta ferida; quebrar com uma batida de Gunad ("— Vazia?") e uma do corpo.

### Dúvidas para o autor

1. **O inglês do diário para quem não lê inglês (L25 e L33).** Pergunta do autor: "O que eu faço? Seria muito ruim para os leitores que não leem inglês? Colocaria nota de rodapé?" Evidência: há três trechos em inglês (L25, L31 e L43; o quarto, L49, é em português) e cada um já vem seguido de uma glosa em português: L27 (a Bíblia como cartilha), L33 (o Inquiridor: cicatriz, cristal, "a frase de burocrata") e L45 ("Genocydo. O caderno era do rei."). O que a glosa não cobre: a "regra um" (escrever o nome toda noite, que a L49 paga), o toque mais frio dos leviantares e o ressentimento "Where was He when the bank took my lab?" (a ferida do apóstata). **Recomendação:** manter o inglês, que é o efeito que o autor gostou (o leitor vê o que Mário vê), sem nota de rodapé (o texto do livro não leva Markdown nem notas, e o roteiro de áudio extrai só a narração, então uma nota ficaria de fora; publicação e áudio estão em pausa, mas voltam) e reforçar a glosa onde falta, em uma frase cada. Texto pronto: no começo da L27, "A primeira regra, dizia a página, era escrever toda noite quem ele era."; depois da L45, "Mais abaixo, Kraviam perguntava onde estivera Deus quando o banco lhe tomou o laboratório." O comentário do L33 ("essas explicações depois dos trechos ajudam a dar uma elucidada") é a mesma saída.
2. **Outra aparição de Gunad antes da cela (L79).** Só há uma menção anterior (cap. 7, "Gunad não está"; Nolan confere que ele não está à mesa antes de falar com Koda), e o cap. 63 paga. **Recomendação: sim**, em 2 a 4 linhas, sem fala, na avenida do cap. 50 (a multidão grita, e um rapaz com um instrumento às costas é o único que não grita), ecoando a "fonte pública seca" do cap. 63; é também o que dá de onde vir ao "nos becos se diz" de Gunad. O cap. 50 é capítulo fechado (mudança pequena: a regra de 2026-11-21 deixa aplicar com a decisão do autor). Cena exemplo e as cinco perguntas em `insights/_inbox.md` (2026-11-28).
3. **A reação de Mário (L37): confirmar.** Texto novo do Claude. Duas escolhas a confirmar: (a) a pergunta "ele próprio veio pelo mesmo desejo de Vonos?" ficou de fora por `conceitos/vonos.md` (L75): incluir é explorar a ligação entre o plano e o que Mário é, e o cap. 54 (L23, "Vonos finalmente enviou o substituto") já a entrega ao rei; (b) a fonte do conhecimento de Kraviam fica em aberto no 52, e o cap. 54 (L33) a responde (Vonos "disse"). **Recomendo** manter assim.
4. **Diálogo do Evangelho: o que o consultor apontou e não apliquei (L131 a L161).**
   - **(a) O lado de Deus na Cruz e o bloco "Nós pecadores..." (L141).** Proposta do consultor: cortar o bloco e pôr o lado de Deus numa cláusula, sem falar de decreto. Minha redação, a partir de Jo 10:18: "...pregaram Jesus numa estaca de madeira, e Ele deixou: ninguém lhe tirava a vida, Ele a dava." **Recomendo** aceitar o corte e a cláusula.
   - **(b) Pai e Filho (L131 e L135).** "É o próprio Javé, que se encarnou" com "O Credor deu a dívida por paga" ainda põe um só agente nos dois lados. O consultor pede marcar "enviado por". **Recomendo** deixar: a decisão de 2026-11-22 reservou Pai e Filho nomeados para o L2.
   - **(c) A dívida com Deus e a culpa pelo irmão (L123).** "Essa conta" cola as duas. Proposta: separar em duas frases. **Recomendo** deixar: a ligação é a confissão de Mário.
   - **(d) O fecho "respondera ao que lhe perguntavam" (L161).** Vale até a L139 (Gunad: "Pagou... com a vida?"); depois do silêncio dele (L143), Mário continua sem pergunta (a Ressurreição). Opções: deixar (o silêncio de Gunad é uma pergunta); ou trocar a L143 por uma pergunta de Gunad ("— E depois de enterrado?"), que mantém o fecho exato, quebra o ritmo do clímax e dá ao músico uma objeção. **Recomendo** a segunda.
   - **(e) "o Cristo" saiu (L135).** A decisão de 2026-11-22 (item 2) previa "Cristo, Cruz e Ressurreição" ditos na cena de Gunad; agora é "Jesus. Significa Javé Salva", sem o título. **Recomendo** "Jesus, o Cristo. Significa Javé Salva", se a decisão vale.
   - **(f) Opcionais do consultor:** "madeiro" por "estaca" (Gl 3:13); introduzir "Javé" antes de "Jesus. Significa Javé Salva"; "pecar é errar" é correta e magra (falta o alvo trocado, Rm 1:25); muletas ("refletiu por um tempo", "sentir na pele", "Continuava atento, ouvindo. Mário continuou.").
5. **Cap. 50, L73, "Benjamim" no POV de Mário.** O cap. 50 apresenta o velho como "um velho de túnica púrpura" (L61) e depois o chama de "Benjamim" (L73), nome que Mário só aprende no diário (L51 do 52). **Recomendo** uma linha: "o sorriso do velho de púrpura não se desfez". Não tocado (capítulo fechado, fora desta rodada).

### Notado e não tocado (para a revisão detalhada)

- **L71, pontuação:** `"Providência", e desta vez ele não tentou usá-la.` (vírgula depois de aspas, depois de ponto). Sugestão: `"Providência." Desta vez ele não tentou usá-la.` (passada linguística).
- **L99, "como fez com Saramant":** o texto só tem o desabamento da Mina (cap. 42, L101); serve como exagero de boato. Se a ideia era a Mina, "como fez com a Mina".
- **L107, o fecho da fala de Gunad** ("Eles só querem a sua voz para legitimar o próprio poder") é frase de efeito que dá lição (regra de `docs/guardrails.md` sobre falas). O autor retocou a frase ("legitimar"), então não mexi; candidata à passada de estilo.
- **Narração que Mário não poderia saber e que não está atribuída ao diário** (varredura do guardião, só observação): L35, "fenda da Auditoria de Vonos" ("Auditoria" só aparece no cap. 18) e "experimento" como rótulo; L51, "Segregação... castas", "Casa dos Grifos", "antraz" (na L17 Mário só reconhece o tipo de fórmula), "Antigo Rei", "Terbs", "Cressadar", "Souhma verdadeiro" (o cap. 24, L115, mostra Mário sem saber o que "Souhma" significa) e o juízo de eleição ("nunca fora um homem redimido pela graça"). A L35 está enquadrada pelo autor ("As anotações no caderno ainda revelavam que"); a L51 não. Sugestão para a revisão detalhada: enquadrar a L51 também como o que o caderno conta.
- **Termos que mudam entre capítulos:** "filho da Herança de Javé" (cap. 52, L35) contra "filho da Aliança" (cap. 54, L33); "Antigo Rei" (cap. 52, L51) contra "Primeiro Rei" (cap. 54, L33).
- **`conceitos/vonos.md`, L56** ("Este plano NÃO é conhecido por nenhum personagem no L1") contra o cap. 54, L23 e L33, onde o rei diz "Vonos finalmente enviou o substituto" e descreve o plano. A nota do canon está defasada; **não alterei canon**, fica para o autor.
- **Âncoras antigas** em `vozes/mario.md` (L27, L61 e L77 do 52): atualizadas para L63, L103 e L123, com o texto atual das falas.
- **Fora desta rodada, não tocados:** o `(* ... )` do cap. 30, L23 ("Matou mais que três?") e o do prólogo, L53 (a sede de sangue de Kate).

## Primeira rodada (2026-11-27): aplicado no texto

| Marcador ou decisão | Nota do autor | Resolução | Commit |
|---|---|---|---|
| Topo (removido) | Planos: a Bíblia antes do diário, com nostalgia e espanto ("como uma Bíblia em português e com encadernação moderna estaria ali?"); depois o diário, com alguns trechos como estão escritos, para a revelação vir aos poucos | A Bíblia abre o capítulo, depois da lamparina (L9 a L15). O diário ganha trechos em primeira pessoa (L25, L31, L41 e L47). | `d5479b6`, refeito depois |
| L13, fórmulas | Mário reconheceria fórmulas de Química? Do ensino médio? | Só o tipo: "hexágonos e cadeias de carbono do tipo que Mário vira no quadro do ensino médio: dava para reconhecê-los, não para lê-los" (L17). | `b90ca24` |
| L13, época | Mário já chegou a parar pra pensar na era que se passa em Ornick? | Não, só no onde (cap. 41), e nunca perguntara quanto dura um ano. Ele folheia o diário até o fim e vê quase trinta anos "contados à maneira daqui"; sem saber quantos meses fazem um ano em Ornick, não passa os anos de Kraviam para os da Terra (L19). O ano de Ornick é mais curto que o da Terra (decisão do autor). A primeira versão da L19 (a soma que caía num ano que Mário ainda não vivera) foi substituída. | `36355a2`, `3c7074a`, `c6891a8` |
| Chat: diário em inglês | "Se Kraviam é americano, o diário estaria em inglês, certo? Mário pode ler inglês, não tem problema. É jovem de classe média alta." | As anotações são de laboratório, em inglês; "O inglês, ao menos, ele lia sem tropeço" (L17). | `3c7074a` |
| Chat: por que o diário foi junto | Proposta: ele estava com o diário de trabalho, por isso os ensaios de química, e o aproveitou para escrever com medo de esquecer quem era | A última anotação do laboratório para no meio de uma frase, e logo abaixo começam os relatos da travessia (L23). A primeira noite traz a "regra um" (L25). | `3c7074a` |
| Chat: evolução da língua | O diário começa em inglês e evolui: primeiro poucas palavras em ornickenho, depois porções maiores de texto | Três estágios nos trechos (L39 a L47) e uma frase de visão geral na folheada (L19). | `a9e6d5b` |
| Chat: Bíblia como cartilha e Providência | Kraviam usava a Bíblia em português para aprender a língua dos pais; a Bíblia em português, mesmo sendo ele americano, pode ser reconhecida por Mário como sinal de Providência | A primeira noite diz "I've been reading it to learn Portuguese, their language" (L25). Mário reconhece a Providência na L27. | `6f1dd3b` |
| Chat: o Inquiridor | Em um trecho, Mário lê sobre o Inquiridor que buscou Kraviam, que pela descrição é o mesmo que buscou Mário | Um trecho novo descreve o homem (L31), e Mário o reconhece (L33). | `ef71fb9` |
| Chat: correção dos leviantares | Leviantares não têm orelhas pontudas; a única diferença perceptível é que os humanos são mais quentes; depois da Segregação, as roupas também distinguem; o teste seguro é um truque elemental, mas é falho (gnocks, leviantares sem treino) | A entrada "Leviantar" da lista de palavras deixa de dizer "orelhas pontudas" e "não envelhecem": "what the Guenayer are. They look just like us, only cooler to the touch" (L41). | `0d5c3cb` |
| Chat: o Inquiridor, único vetor | Mário o viu em vida, então faz a relação; a morte dele pode determinar que Vonos não traz mais ninguém da Terra; a habilidade pode ser só dele. **Fechado depois pelo autor: "Vonos não traz mais ninguém".** | Sem mudança no texto do 52. Registrado como canon (`personagens/inquiridor.md`, `conceitos/inquiridores-sinal.md`, `conceitos/vonos.md`, `capitulos/capitulo-30.md`). | (storybible) |
| Chat: gradação da Providência e gatilho do hino | A percepção da Providência pode ser o primeiro passo de uma gradação que leva a reconhecer a soberania absoluta de Deus e a abdicar do controle; pode ser o gatilho para voltar a cantar "Mais perto quero estar" | A palavra volta três vezes no capítulo, com outro peso: L27 (vem inteira e não o consola), L69 (volta no silêncio da Voz, "desta vez ele não tentou usá-la", e logo vem a vontade de cantar, na L71) e o fecho, L139 ("voltou, e desta vez pesou"; o "pela terceira vez" foi cortado a pedido do autor, commit `5d90eef`). **Atualização de 2026-11-28:** na `main` o autor reescreveu o fecho (`A palavra do começo da noite voltou. "Providência".`) e pôs a palavra entre aspas na L71; saiu também o "e não o consolou" da L27. A gradação segue como direção do autor (ver a segunda rodada, no topo). | `c1e54f5` |
| Chat: respostas às pendências | Cortar "pela terceira vez"; trocar por "mesmas letras" (cap. 49); corrigir a L21; "Vonos não traz mais ninguém"; ajudar a resolver o problema da L19 | Fecho: "voltou, e desta vez pesou" (`5d90eef`); cap. 49, L93 (`aafa5f9`); L21 (`0222b00`); Vonos fechado como canon (storybible); L19 resolvida com o ano de Ornick mais curto (`c6891a8`). | vários |

## A pergunta do autor sobre a Bíblia

**Como estaria ali?** O canon já respondia (decisão de 2026-11-20, PR #20): é a Bíblia dos pais de Kraviam, americano de pais brasileiros. Lore do autor, no chat: ele a usava para aprender a língua dos pais. No texto, a resposta vem do próprio diário, na primeira noite (L25): "the Bible my parents brought from Brazil. I've been reading it to learn Portuguese, their language".

Pontos do texto:

- **Encadernação moderna:** lombada com letras douradas quase apagadas, couro preto puído nos cantos (de acordo com o "couro negro" do cap. 49 e o "couro escuro" do cap. 50, e agora explicado pelo uso), três bordas douradas aparadas num único corte e papel fino que a luz atravessa. Ornick tem prensas manuais de tipo móvel (cap. 41, L152) e papel de linho, então o espanto é do acabamento e da língua, não da impressão em si.
- **Nostalgia:** o livro cede nos Salmos, como cedem quase todas as Bíblias; o cheiro de cola e de papel guardado é "o mesmo de todas as que ele abrira desde criança"; Mário encosta o rosto nas folhas mais tempo do que pretendia. Sem rosto, voz nem nome da família (regra do cap. 31). Sem versículo lido: nenhum verso "responde" à cena.
- **Mãos atadas à frente** (canon de 2026-11-25): ele ergue o livro com as duas mãos juntas.
- **Inferência de Mário (L13):** "Só podia tê-lo trazido alguém que viera de onde ele viera." Mário também é terráqueo e não ignoraria a explicação óbvia (alguém veio antes); o "quem" e o "como" ficam para o diário.
- **O sinal de Providência (L27):** "A Bíblia fizera a travessia na bolsa de um homem que a lia só para aprender a língua dos pais. Por isso, entre todas as línguas em que a Escritura existia, a única que havia em Ornick era a dele. Na doutrina que Mário sabia de cor, aquilo tinha nome: Providência. A palavra veio inteira e não o consolou." É o primeiro "antes dele" do capítulo; o segundo é o fecho ("a pergunta chegara à cela antes dele"). A tese do Ato 3 (a culpa de Lucas não era dele, a teologia não decide) segue para o Garfo: aqui a Providência é percebida, não concluída, e a Voz segue muda (ver `insights/l1-ato3-mario-reconhece-a-providencia-e-a-culpa-de-lucas.md`, risco 4).

## O diário de Kraviam (canon novo, decisões do autor no chat)

- **É o diário de trabalho dele**, um caderno de laboratório (papel milimétrico industrial, ensaios de química com fórmulas nas margens, datas do início do século XXI em esferográfica azul). Estava na mão dele quando a fenda o levou; a última anotação do laboratório para no meio de uma frase (L23). Ele o reaproveitou para escrever e não esquecer quem era. Ecoa o que Nolan supõe no cap. 10, L153 (o diário seria o lugar onde o rei guarda "as memórias que ele precisa manter vivas para não esquecer quem é").
- **Está em inglês**, porque Kraviam é americano. Mário lê inglês sem dificuldade (jovem de classe média alta, curso de idiomas; ficha de Mário atualizada).
- **A língua evolui**, porque Kraviam não recebeu milagre de línguas e aprendeu o ornickenho do modo tradicional (`personagens/genocydo.md`, canon de 2026-08-15): palavras soltas numa lista riscada e corrigida; depois páginas inteiras em ornickenho, sem um risco, com o inglês só nas margens, entre as fórmulas; e as datas rareiam (um só caderno cobre quase trinta anos). O contraste com Mário (que lê o ornickenho "sem esforço") está na letra, sem a palavra "dom", pela regra de POV da ficha de Mário.
- **A confissão da impostura fica no inglês dos primeiros dias** ("I could tell them I am Mark"). O ornickenho dos anos seguintes é o do reinado, o que mantém plausível que o caderno durma ao lado da bacia de prata (caps. 49 e 54).
- **O Inquiridor que o buscou** é o da cicatriz do lábio, o mesmo dos caps. 2, 3 e 30 (ver abaixo).

### Trechos (texto novo do Claude, para o autor reescrever à vontade)

O inglês entra sem tradução, curto e simples. O ornickenho entra traduzido, como no resto do livro, com uma frase de Mário dizendo em que língua está.

1. **L25, a primeira noite (inglês):** "I don't know how many hours have passed. I woke up on the ground, skin raw, shirt stuck to my back. Not dead. Not dead. Rule one: every night I write down who I am. Mark Kraviam. Chemist. Mark Kraviam. So I don't forget. The notebook was in my hand when it happened. Two pens in my pocket. And my bag, with the Bible my parents brought from Brazil. I've been reading it to learn Portuguese, their language."
2. **L31, a página seguinte (inglês), o Inquiridor:** "I keep seeing him. A man had been outside the lab for days. Dark coat. Too still, pointed at me like an arrow. A white scar pulling the left corner of his mouth up, as if he were about to laugh. A blue crystal at his throat. He said he wasn't a kidnapper, he was a bureaucratic vector. Then the gun with no barrel. Write it down. Write it all down." Mário reage na L33: "O ombro direito, que acordara inteiro em Ornick, lembrou o estalo antes dele. A cicatriz no canto esquerdo da boca, o cristal azul no pescoço, a frase de burocrata: era o mesmo homem. Antes de ir buscar Mário, fora buscar Kraviam."
3. **L41, as primeiras palavras de Ornick (inglês com palavras de Ornick):** "The Guenayer feed me and teach me. One word a day, two if I'm lucky. Ornick: the place. Leviantar: what the Guenayer are. They look just like us, only cooler to the touch. Genocydo: the name they gave me, the king who returns. I could tell them I am Mark. I could. But where was He when the bank took my lab? Where was He?" (A primeira versão dizia "the ones with pointed ears who don't seem to age"; o autor corrigiu em seguida: leviantares não têm orelhas pontudas, e a única diferença perceptível é o toque mais frio. Ver "Correção do autor sobre os leviantares", abaixo.) Introdução na L39 ("riscadas e corrigidas, como numa lista de laboratório"). Em seguida, a percepção de Mário (L43): "Mário parou na terceira palavra e ficou ali. Genocydo. O caderno era do rei." É aqui que Mário descobre que o caderno é do rei; o leitor já sabia, pelos caps. 10 e 49, que era o diário de Genocydo.
4. **L47, anos depois (ornickenho, traduzido):** "Faz anos que não escrevo o nome de antes. Hoje tentei. A mão escreveu o outro." Introdução na L45 ("o ornickenho ocupava as páginas inteiras, sem um risco, e o inglês sobrava nas margens"). Fecha a "regra um" do primeiro trecho: o nome de antes é Mark; o outro é Genocydo.

Voz de Genocydo (`temas/tom-e-voz.md`): a ansiedade vaza na sintaxe (repetição, pergunta engolida) e não há autodiagnóstico lúcido. O ressentimento ecoa o cap. 54 ("nunca moveu uma palha para evitar que o meu laboratório falisse") e o espelho com Mário é o do cap. 21 ("Você podia ter agido, e não agiu"). Nenhum trecho fecha em aforismo.

Invenções mínimas dos trechos: a "regra um"; o nome Genocydo "dado" pelos Guenayer (o canon só dizia que ele assumiu o nome do Primeiro Rei); a observação do toque mais frio dos leviantares (regra do autor, abaixo); a vigília de dias do Inquiridor junto ao laboratório e a frase "vetor burocrático" dita também a Kraviam (a frase é do cap. 3).

No resumo de Kraviam (L35) entrou "americano de pais brasileiros", que sustenta o cap. 54, L27; saiu "ferido, com o corpo lacerado pela passagem cósmica", que o primeiro trecho já mostra.

## O Inquiridor da cicatriz (ideia do autor)

O que o canon já dava: o homem de casaco escuro, "o corpo inteiro apontado para ele como uma seta", com a cicatriz esbranquiçada no canto esquerdo da boca, vigia Mário na Terra (cap. 2, L47 e L151), atira três vezes e diz "Eu não sou um sequestrador, garoto, sou um vetor burocrático" (cap. 3, L46 a L64) e é lembrado por Mário como "executor de olhar gélido e cicatriz no rosto" (cap. 5, L27). Reaparece no cap. 30 (POV de Kate), "com a calma de quem executa a mesma rotina há anos", e é morto por Gaviorn'l. A storybible já dizia que Kraviam e Mário "vieram pelo MESMO mecanismo" (`conceitos/inquiridores-sinal.md`) e que Kraviam chegou ferido. A ideia do autor acrescenta o mesmo agente.

Cuidados e limites:

- **O Inquiridor já morreu (cap. 30), e isso não atrapalha.** Eu tinha apontado que Mário não sabe da morte; o autor respondeu que Mário o viu em vida, então faz a relação. O reconhecimento é do rosto e da frase, não do destino dele.
- **A morte vira canon (autor, 2026-11-27; a primeira formulação era "pode", e o autor fechou com "Vonos não traz mais ninguém"):** a capacidade de atravessar entre os mundos é **específica desse Inquiridor**, e a morte dele determina que **Vonos não traz mais ninguém da Terra**. Kraviam e Mário são os dois únicos terráqueos trazidos. O "vetor" da frase dele passa a ser literal. Registrado em `personagens/inquiridor.md`, `conceitos/inquiridores-sinal.md`, `conceitos/vonos.md` e `capitulos/capitulo-30.md`. Cabe ao L2 (ninguém mais virá) e a um capítulo futuro em que alguém conte a Mário que ele morreu (Kate esteve lá); o cap. 52 não precisa de mais nada.
- **A longevidade fica em aberto.** O mesmo agente com 20 a 25 anos da Terra (quase trinta de Ornick) entre as duas buscas pede um corpo que envelhece pouco (leviantar?), e o canon não diz de que espécie é o Inquiridor. O texto não afirma nada: o trecho não dá idade, e Mário só reconhece o rosto e a frase.
- **A frase "vetor burocrático"** é a marca mais forte (a cicatriz sozinha podia ser "cicatriz ritual", comum à Ordem). Se o autor preferir só a descrição, cortar a frase é uma linha.
- **Não revela o plano de Vonos.** O Inquiridor só aparece como o homem que arrancou os dois. O conflito de canon sobre o plano no diário (abaixo) continua como estava.
- **O contraste com a pele em carne viva do primeiro trecho** já está no ombro de Mário, que "acordara inteiro"; a Voz tinha dito isso a ele no cap. 26, L167. Não foi preciso dizer mais.

## Correção do autor sobre os leviantares

Eu tinha escrito, na lista de palavras do diário, "leviantar: the ones with pointed ears who don't seem to age". A origem do erro foi a fala de Kraviam no cap. 54, L33 ("gentalha de orelhas pontudas"), que li ao pé da letra. O autor corrigiu no chat:

- **Leviantares não têm orelhas pontudas.** A única diferença perceptível em relação aos humanos é que os humanos são **mais quentes** ao toque.
- **Depois da Segregação, as roupas** passaram a distinguir os dois grupos. A Segregação começou depois da Guerra do Grifo, então nos primeiros anos de Kraviam em Ornick não havia marca nenhuma além do toque.
- **Para ter mais certeza**, pede-se um **truque elemental**. A métrica é **falha**: os gnocks não têm poder, e há leviantares que ainda não aprenderam truques.

Aplicado: a entrada do diário (L41) vira uma observação de químico, "they look just like us, only cooler to the touch", e a regra entrou em `conceitos/cosmologia.md`, `conceitos/glossario.md` e `conceitos/segregacao.md`. Na ficha de Genocydo, a "ausência de aura leviantar" ganhou o calor das mãos, que é o que um humano tem a mais.

**Cap. 54, L33 (corrigido a pedido do autor, commit `bc619f8` do Livro):** Kraviam dizia "Para esta gentalha de orelhas pontudas e ferreiros ignorantes". Era a única linha do livro que dava orelhas pontudas a leviantares (as de Lakand, nos caps. 43 e 60, são de lobo). Agora diz "Para esta gentalha de pele fria e ferreiros ignorantes": mantém o desprezo, segue o canon e casa com a observação do diário no cap. 52 ("cooler to the touch"). "Sangue frio" também serviria, com o duplo sentido da expressão; o autor liberou a correção sem escolher entre as duas, e fiquei com a primeira que sugeri.

## Canon desta decisão

- **Leviantares:** sem orelhas pontudas; os humanos são mais quentes ao toque; roupas distinguem os grupos só depois da Segregação (regra do autor, 2026-11-27).
- **O ano de Ornick é mais curto que o da Terra** (decisão do autor, 2026-11-27, ao resolver a L19): 8 a 10 meses de 32 dias (256 a 320 dias); valor exato no L2. Os "quase trinta anos" de Kraviam são anos de Ornick (20 a 25 da Terra), e o "início do século vinte e um" fecha com os anos 2020 de Mário. Conta, para Mário tendo saído da Terra por volta de 2025: 8 meses (0,70 ano) dá 20,3 anos terrestres e a última anotação do laboratório em ~2005; 9 meses (0,79) dá 22,9 e ~2002; 10 meses (0,88) dá 25,4 e ~2000; 12 meses (1,05) dá 30,5 e ~1995, que é o problema original. **Conferir as estações do L1** (`conceitos/cosmologia.md`).
- **Gradação da Providência (direção do autor):** a mesma palavra marca três degraus no 52 (rótulo; deixa de ser usada e dispara o canto; volta nomeada no fim, na forma que o autor deu em 2026-11-28) e leva, no Garfo, a reconhecer a soberania e a abdicar do controle. O canto de Mário segue "sem saber por quê"; o gatilho é visível ao leitor.
- **Bíblia de Kraviam:** em português, dos pais dele, que a trouxeram do Brasil; na bolsa da travessia; couro preto, bordas douradas, papel fino. Ele a lia para aprender a língua dos pais, como cartilha. Por isso o único exemplar da Escritura em Ornick está em português, e Mário o reconhece como sinal de Providência (cap. 52, L27).
- **Diário:** caderno de laboratório em inglês, reaproveitado como diário no dia da travessia; evolui para o ornickenho em três estágios; quase trinta anos entre a última anotação do laboratório e a última página (o "quase trinta anos de ausência" do cap. 54, L27 e L33).
- **O Inquiridor da cicatriz do lábio** buscou Kraviam na Terra, no início do século XXI, antes de buscar Mário (`personagens/inquiridor.md`). A capacidade de atravessar é só dele, e a morte dele (cap. 30) encerra as chegadas: Vonos não traz mais ninguém da Terra (canon do autor, fechado em 2026-11-27).
- **O que Mário sabe depois do diário:** alguém da Terra veio antes (a Bíblia), o nome (Mark Kraviam), o ofício (química), a origem (americano de pais brasileiros), que o mesmo Inquiridor buscou os dois, o nome que o rei carrega (Genocydo, dado pelos Guenayer) e os quase trinta anos. Do resumo do experimento de Vonos (L35) sai também uma pergunta aberta, na L37: os deuses daquele mundo conheciam Deus e tinham deixado o planeta sem a Escritura de propósito? E quem contara aquilo a Kraviam? (o cap. 54, L33, responde: Vonos).
- **Gunad não sabe da traição do pai no L1** (decisão do autor, 2026-11-28; canon: descobre no L2). No cap. 52 só repete boatos de rua e o que o bairro viu; não sabe do pacto com Terbs nem do plano de Vonos; não entende a língua do hino, então não pode saber que a canção fala de Deus.
- **"Ornick" também significa "gigante"** em ornickenho (diário de Kraviam, L43, texto do autor de 2026-11-28); o alcance fica para o L2 (`conceitos/glossario.md`).
- **O diálogo do Evangelho a Gunad** (L111 a L145) é do autor, com as correções de lógica e de doutrina do consultor teológico (2026-11-28): Deus "não é um dos deuses do Limbo"; o "a que preço" nasce do costume de Ornick (os deuses mandam o templo cobrar); a dívida é com o Criador, "não com o templo"; Jesus, "Javé Salva"; "O Credor deu a dívida por paga, e Ele vivia"; o crente "ainda vai morrer, mas vai ressuscitar".
- **Mário lê inglês sem dificuldade** (ficha de Mário) e nunca perguntara "quando" Ornick está; o onde ele já tinha: outro mundo, duas luas, mês de trinta e dois dias.

## Para o autor decidir

1. **A conta da época (alerta A12): resolvida.** O autor pediu ajuda e escolheu, entre quatro saídas (ano de Ornick mais curto; datas do diário nos anos 90; mundos que não andam juntos; ajustar o número do cap. 54), "ano de Ornick mais curto" (commit `c6891a8`). Usa a variável que já estava em aberto (o ano, decisão de 26/11) e não mexe no cap. 54. **Em aberto, para o L2:** fixar o número de meses (8 a 10) e conferir as estações do L1 (com ~110 dias, o L1 ocupa 34% a 43% do ano; o frio precisa durar uns 110 dias para valer "sem troca de estação"). **Semente:** a incógnita pode pagar no L2, quando alguém (Orval, o calendário) disser quantos meses faz o ano e Mário refizer a conta (`temas/sementes.md`, #35).
2. **A Providência no 52 e o risco 4 (resolvido pela direção do autor).** Eu tinha apontado que nomear "Providência" já no 52 antecipa uma palavra que o plano do Ato 3 reservava ao Garfo. O autor respondeu que a percepção é o primeiro degrau de uma gradação (soberania absoluta, depois abdicar do controle) e o gatilho do hino. Mantive a tese fora: o capítulo só faz a palavra mudar de peso (L27, L69, L139), e a Voz segue muda. Detalhe da gradação em [Ato 3](../insights/l1-ato3-mario-reconhece-a-providencia-e-a-culpa-de-lucas.md). O "pela terceira vez" da L139 foi cortado a pedido do autor: o fecho dizia "A palavra do começo da noite voltou, e desta vez pesou." (o autor o reescreveu em 2026-11-28: `A palavra do começo da noite voltou. "Providência".`)
3. **Os quatro trechos do diário** são texto novo: aprovar ou reescrever. O inglês entra sem tradução; se preferir uma glosa em português depois de cada trecho, é uma linha.
4. **Cap. 49, L93: resolvido.** O autor mandou trocar, e "as mesmas palavras" virou "as mesmas letras" (commit `aafa5f9`): com o diário em inglês e a Bíblia em português, não são as mesmas palavras, e Nolan, que não distingue as línguas, só vê o mesmo tipo de letra. A inferência dele (os livros estariam na língua do Estrangeiro) se mantém.
5. **L21: resolvido.** O autor mandou corrigir o deslize da edição pelo GitHub, e a linha diz "Havia um nome na folha de rosto: Mark Kraviam." (commit `0222b00`).
6. ~~Cap. 54, L33, "orelhas pontudas"~~ **Resolvido:** o autor mandou corrigir, e virou "gentalha de pele fria" (commit `bc619f8`). Se preferir "sangue frio", é a troca de duas palavras.
7. **"Vonos não traz mais ninguém da Terra": resolvido.** O autor fechou como canon (era "pode"). Ficha do Inquiridor, Vonos, Inquiridores do Sinal, cap. 30, sementes e índice atualizados.

## Notado e não tocado (para a revisão detalhada)

- O diário traz o plano de Vonos (L35: "cobaia de um experimento grandioso"). `conceitos/vonos.md` diz que nenhum personagem o conhece no L1. A decisão de 2026-11-20 já aceitou que chega a Mário no cap. 52, e Kraviam o repete no cap. 54 (L33). É o conflito 3 de [Ato 3: a Providência e a culpa de Lucas](../insights/l1-ato3-mario-reconhece-a-providencia-e-a-culpa-de-lucas.md).
- "Antigo Rei" (cap. 52, L49) contra "Primeiro Rei" (cap. 54, L33).
- L49: "o câncer corroeu os seus próprios lábios nascidos do laboratório secreto" não fecha a sintaxe.
- L49: "destilar o antraz": antraz é agente biológico; para um químico, "pó letal" ou "toxina" seriam menos discutíveis.

## Conexões

- [Gunad no cap. 52](../insights/l1-cap52-gunad-ouve-o-evangelho-completo.md): a conversa que vem depois do diário (L71 a L139); não mudou, a não ser pelo fecho (a palavra que pesa).
- [Genocydo](../personagens/genocydo.md): objetos da travessia, o diário e a língua.
- [Inquiridores do Sinal](../personagens/inquiridor.md): o Inquiridor da cicatriz do lábio buscou Kraviam e Mário.
- [Cap. 30](../capitulos/capitulo-30.md): a morte do Inquiridor da cicatriz.
- [Vonos](../conceitos/vonos.md): a via da Terra fechada com a morte do Inquiridor.
- [Cosmologia](../conceitos/cosmologia.md) e [Segregação](../conceitos/segregacao.md): como se distingue um leviantar de um humano.
- [Mário](../personagens/mario.md): lê inglês sem dificuldade.
- [Cronologia do Livro 1](../temas/cronologia-l1.md): alerta A12.
- [Sementes](../temas/sementes.md): #2 (a Bíblia) e #15 (o diário).
- [Rodada 50, cap. 50](2026-11-25-rodada-50-cap50.md): a harmonização anterior do cap. 52 (batida, guarda, lamparina).
