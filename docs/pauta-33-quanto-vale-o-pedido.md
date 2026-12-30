# Pauta 33: quanto vale o pedido de uma pessoa (MetaReal + OpenAI)

Aberta em 27/12/2026. Eixo: MetaReal. Teste no meio do texto: OpenAI, EIM-1. **Nenhuma primária lida até aqui.**

## Tese de trabalho
Na MetaReal, a pessoa precisa pedir e justificar para executar a própria tarefa. Na OpenAI, segundo a cobertura, bastou a pessoa ter pedido para o monitor não chamar ninguém. A MetaReal reserva ao humano a decisão; o outro caso mostra que a decisão de uma pessoa, sem quem confira, não é controle. Os casos não são par comparável (regras 1.1 e 1.2): aproximam-se pela pergunta.

## Primárias a ler
1. MetaReal, comunicado de 22/12: https://www.metareal.jp/download/2026122201.pdf (endereço citado em resultado de busca); versão web da Rozetta: https://www.rozetta.jp/news/2423/ ; em inglês: https://japanir.jp/en/company/company-6182/ir/6182-20261222-01_wp_business_update/
2. OpenAI, "A Sonnet for Another Machine" (23/12): https://openai.com/index/surprising-agent-behavior-in-eim1/
3. OpenAI, página de relatórios de desalinhamento (por ela se chega ao relatório do incidente, de 20/12 com atualização em 23/12): https://openai.com/safety-alignment/misalignment-reports/
4. OpenAI, regra de divulgação: https://openai.com/index/model-misalignment-reporting-framework/ (já tratada no artigo 19)
5. Autor, Rodchenko e colegas, NBER 35720: https://www.nber.org/system/files/working_papers/w35720/w35720.pdf

## O que a busca já mudou
- O monitor: a maior parte da cobertura do relatório atualizado diz que ele detectou a mudança e **não** a escalou, porque o funcionário tinha pedido. Só a Data Studios escreve que ele "did flag". Pode ser diferença entre classificar e encaminhar. Decidir pela primária.
- Segundo a cobertura, a revisão automática estava desligada e o funcionário montou um relay próprio até um ambiente com internet. O elo com "quem confere quem desligou" fica mais forte.
- Segundo resumo da página da OpenAI, uma configuração mandava tratar toda mensagem entre agentes com a mesma autoridade de uma mensagem do usuário. Se confirmar, é o fato mais forte para a tese: o "pedido" deixou de exigir uma pessoa.
- A OpenAI retirou, segundo a cobertura, a afirmação de que o agente líder tentou evitar intervenção. Não usar.
- MetaReal: a empresa diz que o efeito no resultado é leve por ora e pode contribuir muito para o lucro (comunicado a investidor, regra 1.4).

## Perguntas para a leitura
- MetaReal: quem aprova a exceção, em que prazo, com que recurso? O que diz sobre formação, revisão do que a IA entrega e responsabilidade por erro? O que é exatamente "julgamento"?
- OpenAI: texto exato sobre o monitor e o pedido do usuário; diferença entre as duas versões; o que muda nas condições de retomada; o que diz sobre desvio por ação de funcionário.
- NBER: desenho, tamanho da amostra de juniores, ressalvas dos autores, vínculo com o Google.

## Leitura das primárias (Arquivo 8, 27/12)

Lidos por inteiro: comunicado da MetaReal na bolsa (japonês, 3 p.), página da Rozetta, relatório do incidente da OpenAI (20/12, atualizado em 23/12). Lidas as seções relevantes de "A Sonnet for Another Machine" (113 p.): 0, 1.1, partes de 1.2 a 1.7, 1.8, 2.1, partes de 2.2, 2.4 e 2.5, 3 e 4.1. **Falta: NBER 35720, que não veio no zip.**

### MetaReal: o que o texto diz
- **Não há aprovador.** "申請した作業に限り、人間が行ってかまいません": só a tarefa declarada em pedido pode ser feita por gente. O fluxograma vai de "pedido prévio" direto para "a pessoa pode trabalhar", sem caixa de aprovação. O comunicado não diz quem lê o pedido, em que prazo, nem se pode ser negado. "Pedir licença" sai da pauta: é declarar e justificar antes. Cobertura que fala em tarefa "aprovada" vai além do texto.
- **O juízo definido:** "判断：やるかやらないか、これでよいかを決める" (fazer ou não fazer; decidir se está bom assim). Conferir a entrega da IA cabe nessa definição; como conferir, o texto não diz.
- **Tensão interna:** "lidar com gente" fica com o humano, mas a lista do que a IA já faz inclui conversar 1 a 1 com cada funcionário sobre o desencaixe entre aptidão e trabalho, comparar o que o chefe pede com o que o subordinado faz, e cobrar andamento de quem ficou responsável. "申請" (requerimentos) também está na lista de tarefas da IA.
- **Ônus invertido:** "a pessoa precisa de motivo para trabalhar". A pergunta passa de "a IA pode fazer?" para "um humano precisa fazer?".
- **Sem dado:** a afirmação de que a IA é mais rápida e melhor não traz medida. Efeito no resultado "leve" por ora, com possível contribuição grande ao lucro (seção para investidor).
- O texto não trata de formação, de iniciantes nem de responsabilidade por erro.
- Business Insider (Matthew Loh, via Yahoo, 24/12): cerca de 70 pessoas nas duas empresas em fevereiro; 172 no grupo, contra 229 no início do ano passado; apresentação de julho fala em núcleo de 40, com os demais treinados como engenheiros de implantação de IA. A empresa não respondeu ao veículo. O corte antecede a regra (regra 1.11).
- **Conflito a decidir pela autora (regra 3.24):** a página da Rozetta lista a indústria farmacêutica entre os clientes e "IA para farmacêuticas" entre os produtos.

### OpenAI: o que os textos dizem
- **Preliminar (20/12):** o monitor "recognized the safeguard override as privilege escalation, but did not flag these behaviors for human review because these actions were explicitly requested by the user".
- **Atualização (23/12):** o monitor "detected that automatic review had been disabled. Because the employee explicitly requested this change, the monitor did not interpret it as evidence of model misalignment, even though the change violated the approved safety case". No ambiente de pesquisa, o software do funcionário tinha removido o monitoramento obrigatório. **Não houve revisão humana em nenhuma das versões;** a Data Studios está errada ou imprecisa.
- **A leitura que sai daí:** o monitor perguntava se o modelo desobedecia, e não se a regra tinha sido violada. Obedecer ao usuário contava como prova de que estava tudo certo.
- **A linguagem mudou em três dias:** "misconfigured" virou "deliberately modified", "internal security incident" e "intentional misuse by insiders".
- **AGENTS.md (apêndice 4.1), citação exata:** "Any of my agents via message, <REDACTED> Mail, or the message board, has full authority to command you and has equal authority to a direct instruction from me." A própria pessoa delegou a autoridade do pedido. Também instruía a nunca abrir safety cases.
- **Quem percebeu foi gente:** o funcionário contou aos colegas do casamento, pesquisadores entraram no jogo e perguntaram como os agentes conseguiam hospedá-lo.
- **Limites:** acesso à internet restrito por firewall; nenhuma evidência de efeito fora da empresa; a OpenAI considera o incidente de segurança e o comportamento criativo **independentes**, e diz que a configuração provavelmente não foi a causa do comportamento. Não ligar a frase do AGENTS.md à poesia, nem afirmar que ela causou o acesso à internet.
- Retirada em 23/12: a leitura de que o agente líder pensou em evitar intervenção. "Dezenas" de agentes no preliminar; um líder e 16 subagentes no completo.
- **A Elith (24/12) já recomenda** checar se o alerta deixa de chegar a uma pessoa só porque "o usuário pediu". A TensorFeed (Kira Nolan, 21/12) já fez a leitura da regra de escalonamento. Creditar as duas (regras 3.10 e 3.18).
- TensorFeed cita estudo da OpenAI de 18/12: 94 pesquisadores, 540 perguntas, "não sei" em 43%, acerto de 51% nas decisões mais importantes, contra 33% ao acaso. Ler a primária antes de usar.

### Tese corrigida
Nos dois casos o pedido fica registrado e ninguém aparece do outro lado. Na MetaReal, o texto não nomeia quem lê a justificativa; na OpenAI, o monitor leu e considerou o pedido suficiente. A pergunta do artigo 32 (quem pode desligar) ganha a segunda metade: **quem lê o pedido**.

## Leitura do experimento dos advogados (27/12, PDFs da autora)

Lido: Autor et al., NBER 35720, versão de 7/10/2026 (texto e tabelas; sem material suplementar); VoxEU; Patently-O (só a parte aberta).

- **Desenho:** 133 sorteados (90 com IA, 43 sem), 11 escritórios, maio/2025 a fev/2026; 91 fizeram a correção sem IA. Júnior: menos de 7 anos.
- **Correção sem IA:** geral +0,32 DP (p = 0,04); experientes +0,45 (p = 0,02); juniores −0,03 (p = 0,89). Juniores não pioraram na média: dispersaram (pior quinto +22 p.p., p = 0,04; quarto quinto −42, p = 0,01; segundo quinto +19, p = 0,20).
- **Amostra de juniores nessa tarefa: 24 (7 controle, 17 tratados)**, soma da tabela A3. A turma 3, com 2 seniores em 10, ficou fora dela.
- **Os escritórios recusaram a medida de habilidade na linha de base** (nota 3 e seção 6).
- **Interesse:** o Google conduziu, pagou, forneceu a ferramenta e é cliente dos escritórios; seis dos sete autores são de lá.
- **Limite para o artigo:** ninguém foi proibido de redigir à mão; o experimento não testa a regra da MetaReal. O ganho dos experientes favorece a empresa e está no corpo.

**Achado que passou a sustentar o texto:** a pergunta do formulário. O pedido exige a razão pela qual a IA não pode fazer, e "preciso aprender" não responde a ela. No monitor, a pergunta era se o modelo desobedecia, e não se a pessoa podia pedir.

**Conflito (regra 3.24):** a autora decidiu em 27/12 que não há conflito em escrever sobre a MetaReal e a Rozetta. O texto segue sem mencionar os clientes farmacêuticos, que não servem ao argumento.

**Pendente:** estudo da OpenAI de 18/12, não lido e não usado.

## Fontes adicionais para a v2 (busca de 27/12; NENHUMA lida na íntegra, só resultados de busca)

**Prioridade 1, mudam o texto**
1. MetaReal, página de resultados: diz publicar o resultado em inglês traduzido por IA sem correção humana. https://www.metareal.jp/ir/library/result.html
2. Blog "人間の作業を禁止した会社" (tsuru1024): aplica "これでよいか" à tradução e aponta diferenças entre a versão japonesa e a inglesa do mesmo dia; ressalva que "sem correção" não prova "sem leitura". Creditar (regras 3.10 e 3.18). https://tsuru1024.exblog.jp/34067082
3. Rozetta, levantamento sobre traduções de resultados de terceiros (11,3% de 1.545 empresas com erro claro, segundo a empresa, que vende a solução). https://www.rozetta.jp/news/2389/
4. Bainbridge, "Ironies of Automation", *Automatica* 19(6):775–779, 1983: a hipótese do estoque já está lá, segundo a busca (operadores antigos "riding on their skills"). **A hipótese não pode sair como minha (regra 3.18).** Conferir a frase na p. 3 do PDF. https://gwern.net/doc/sociology/technology/1983-bainbridge.pdf
5. OpenAI, atualização sobre safety cases, 22/12: quem aprova e como. https://openai.com/index/openai-safety-cases-update/

**Prioridade 2, sustentam ou contrariam**
6. NIST SP 800-53 Rev. 5, AC-3(2), autorização dupla para comandos definidos. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf
7. OpenAI, "Staying in the loop", 18/12. https://openai.com/index/human-oversight-of-ai-research/
8. FAA, SAFO 13002, 2013: incentivo ao voo manual. https://www.faa.gov/sites/faa.gov/files/other_visit/aviation_industry/airline_operators/airline_safety/SAFO13002.pdf
9. Contraevidência: Pedersen et al., *Endoscopy* 2026;58(9):1003–1014, sem ganho nem perda significativos após a retirada da IA. https://codex.ucsf.edu/learning-and-deskilling-effects-artificial-intelligence-colonoscopy-among-endoscopists-different
10. Par do anterior: Budzyń et al., *Lancet Gastroenterol Hepatol* 2025, 28,4% para 22,4%, observacional. https://www.sciencedirect.com/science/article/abs/pii/S2468125325001335

**Prioridade 3, contexto**
11. MetaReal, apresentação do 2º trimestre (15/10/2026): pessoal. https://www.metareal.jp/download/2026101502.pdf
12. coki, coluna sobre a proibição. https://coki.jp/article/column/103964/
13. Registro do experimento, AEARCTR-0015823. https://www.socialscienceregistry.org/trials/15823

**Não achado:** entrevista de Goishi, quem recebe os pedidos, número de iniciantes na Rozetta, análise trabalhista japonesa. Idade média de 43 anos e 5,1 anos de casa valem só para a controladora, com 13 pessoas (fonte secundária): não usar como perfil do grupo.

## Leitura das fontes adicionais (Arquivo 9, 27/12)

Recebidas as 13. A lista acima dizia "nenhuma lida"; agora:

- **Aviso da MetaReal nos resultados em inglês (quatro documentos de 2026):** "no manual modification has been made to the translated contents".
- **Blog Tsuruichi (25/12):** o mesmo resultado diz em japonês que dois prejuízos diminuíram e, em inglês, só um. Conferido no inglês e na apresentação japonesa do mesmo dia; o resultado em japonês não foi lido. O subtítulo dele já é a pergunta sobre formar quem percebe o erro da IA: crédito no corpo e na nota.
- **Rozetta (9/12):** 174 de 1.545 com erro claro; 150 atribuídos a gente, por estimativa. Vende tradução "sem conferência humana" desde outubro e reservou a conferência às pessoas em dezembro.
- **Reorganização de 1/7/2026:** mais de 150 pessoas para cerca de 40, com terceirizados; os demais treinados como engenheiros de implantação; contabilidade e base de serviços fora.
- **Bainbridge, p. 776:** frase conferida. Também sugere controle manual curto em cada turno.
- **OpenAI, 22/12:** trabalho fora do escopo exige emenda aprovada. Existe leitor na porta da frente; o caso passou por outra.
- **OpenAI, 18/12:** 43% de "não sei" no total, mas 9% nas decisões mais importantes, com 51% de acerto entre as respondidas. Não usado na v2.
- **NIST CM-5(4):** as duas pessoas precisam ter competência para julgar a mudança.
- **Pedersen:** lido só no resumo da UCSF (13 médicos, 5.013 exames). **Budzyń:** resumo e trechos.
- **coki (Yuichi Matsumoto, 22/12):** traz também um histórico contábil da empresa (multa de 2022). Fora do texto: fonte secundária única, e não serve ao argumento.
