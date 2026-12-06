# Críticas a "Onde a regra não chega" (versão 2), atualizadas para "O ouvido de fora" (versão 4)

*Revisão de 6 de dezembro de 2026 · acompanha a versão 4 em arquivo separado*

## Decisões da autora (6/12/2026)

1. Manter as duas hipóteses polímatas (Polanyi e canto): **mantidas**.
2. Passagem do canto: **ancorada em experiência própria**, em primeira pessoa, sem generalizar para percepção vocal.
3. Parágrafo sobre desvio de processo na indústria farmacêutica: **descartado**, por risco de conflito com a Biolab.
4. Número da Imprivata: **aprofundado**, porque havia como melhorar a evidência (ver 1.6).
5. Título: **"O ouvido de fora"**.

## Síntese

1. **Rigor.** A tese é sobre seis documentos, mas o texto a apresenta como diagnóstico de "a regra". Falta critério de seleção do corpus, a grade de três perguntas omite a consequência (que o próprio texto discute), e a contagem dos quatro parâmetros usa o livro da autora como régua, em três textos.
2. **Estratégia.** O texto descreve onde cada regra para, mas não diz quem paga a conta disso nem que decisão alguém deveria tomar na segunda-feira. O achado com mais valor estratégico (quem sabe onde o agente erra é quem opera, e essa pessoa não tem canal) está nos dados e não é nomeado.
3. **Provocação.** O texto é honesto e bem verificado, mas educado demais: abre com a parte menos surpreendente (uma lei estadual) e esconde a mais forte (o agente derrubado por direito de nome, sem nenhuma lei sobre IA) no meio da seção de educação.

---

## 1. Rigor metodológico

### 1.1 Seleção do corpus

O texto diz "a regra mais completa que li esta semana". O corpus é de conveniência: seis documentos de naturezas diferentes (lei estadual, resolução de conselho profissional, guia voluntário de acreditadora, contrato privado, parecer de conselho de educação, página de produto). Isso não invalida o argumento, mas limita o que ele pode afirmar.

- **Problema:** o título e o fechamento generalizam ("onde a regra não chega", "nenhum dos dois pergunta") como se a amostra fosse representativa.
- **Correção mínima (aplicada na v3):** declarar o corpus como conveniência e restringir a tese a "estas seis regras".
- **Correção forte (para uma v4 ou artigo seguinte):** protocolo explícito de seleção (por exemplo, todos os documentos normativos sobre agentes publicados em saúde e educação entre junho e dezembro de 2026, em três jurisdições), com a lista de excluídos e o motivo.

### 1.2 A grade de análise não tinha origem nem estava completa

As três perguntas (a quem se aplica, a quem se reporta, em quanto tempo) aparecem como evidentes. A literatura de prestação de contas tem uma grade consolidada: Mark Bovens (2007) descreve a relação entre ator e fórum com dever de explicar, possibilidade de julgamento e consequência.

- **Problema:** sem a consequência, a grade esconde a fraqueza central de Washington ("sem dente novo"), que o próprio texto registra e depois não usa. Também esconde o ponto forte do padrão de escolas (revogação com anúncio público).
- **Correção (aplicada na v3):** quatro perguntas ancoradas em Bovens, mais uma quinta coluna declarada como da autora. A tabela torna a comparação auditável pelo leitor.
- **Verificar:** referência completa de Bovens (*European Law Journal*, v. 13, n. 4, 2007) e se a paráfrase está fiel ao texto.

### 1.3 A contagem dos quatro parâmetros tem três vieses

1. **Régua da autora.** Os parâmetros vêm do livro da autora, e o teste procura a ausência deles em textos de terceiros. É um desenho que tende a confirmar a tese.
2. **n = 3**, de naturezas diferentes (um fornecedor, dois artigos de opinião).
3. **Contagem de vocabulário.** Um texto pode tratar de frequência de casos de fronteira sem usar essas palavras (por exemplo, "out-of-distribution", "edge cases", "drift", "monitoramento pós-implantação").

O texto v2 já reconhecia o terceiro ponto. A v3 nomeia os três e rebaixa a contagem a "indício".

**Para um artigo futuro:** livro de códigos com sinônimos por parâmetro, corpus maior (20 textos ou mais), dois codificadores independentes e concordância medida (kappa de Cohen). Isso transformaria a contagem em achado.

### 1.4 Tese sem teste de falsificação

"Nenhum pergunta o que o agente sabe" precisa de uma definição do que contaria como perguntar. Sem isso, qualquer contraexemplo pode ser descartado como "não é bem isso".

- **Contraexemplos prováveis, não lidos:** NIST AI Risk Management Framework (função de medição) e artigo 15 do AI Act europeu (acurácia e robustez de sistemas de alto risco). Também normas de gestão de IA como a ISO/IEC 42001. Se algum deles exigir avaliação de desempenho fora do uso pretendido, a tese precisa recuar ou se diferenciar com precisão (por exemplo: exigem medir acurácia média, e não identificar onde o erro vem com confiança).
- **Aplicado na v3:** objeção explícita, marcada como [A VERIFICAR].

### 1.5 Inferência causal no caso Einstein

A v2 dizia "a regra que funcionou parou um produto com nome". O que parou o produto foram notificações de cessação de duas empresas privadas, uma delas licenciadora do nome. Não foi regra pública.

- **Correção (aplicada na v3):** o caso vira a abertura e o argumento central da seção, com o fundamento jurídico declarado como não verificado.
- **Verificar:** a base das notificações (termo de uso da Instructure, direito de nome da CMG ou outra). Se a reportagem original ou um comunicado detalhar, a frase "nenhuma lei sobre IA foi necessária" ganha força ou cai.

### 1.6 Dado fraco usado como contexto

O número da Imprivata (72%) vem de pesquisa encomendada por fornecedor de controle de identidade, sem base definida por percentual, e o advérbio "ao menos ocasionalmente" vem do *TechInformed*. A v2 já declarava isso, mas o número ainda fazia trabalho argumentativo.

- **Aplicado na v3:** o número aparece como sinal de existência do fenômeno, não como medida de tamanho.

**Aprofundamento na v4.** A busca por medida independente não achou nenhuma pesquisa representativa e sem patrocinador. Achou o suficiente para triangular:

| Fonte | Patrocinador e executor | Quem respondeu | Achados | Limitações |
|---|---|---|---|---|
| Imprivata (set. 2026) | Imprivata (controle de identidade); Vanson Bourne | 250 líderes americanos de segurança de identidade ou estratégia de IA | 72% com IA implantada sem aprovação de TI ao menos ocasionalmente; 37% com provisão de agentes improvisada ou não aprovada; 86% razoavelmente confiantes de controlar as ações dos agentes | Fornecedor interessado; redação das perguntas, datas de campo e margem de erro não divulgadas nos textos lidos; o 86% muda de redação entre veículos |
| Wolters Kluwer Health (jan. 2026) | Wolters Kluwer (apoio à decisão clínica); CITE Research | 518 profissionais, metade assistenciais e metade administrativos, dez. 2025 | 40% encontraram ferramenta não autorizada; quase 20% usaram; 10% usaram em cuidado direto | Fornecedor de ferramentas aprovadas; "quase 20%" no comunicado e 17% em texto de análise do mesmo dia |
| Pungitore e Mosier, Univ. do Arizona (2026) | Acadêmico | 44 clínicos de uma instituição | 43 de 44 usaram IA no trabalho em 6 meses; ferramentas não institucionais comuns | Taxa de resposta de cerca de 2,2%, autosseleção, sem revisão por pares indicada; não usado |

**Achado novo, com valor argumentativo.** Na pesquisa da Imprivata, os 72% e os 86% somam 158%, o que obriga pelo menos 58% da amostra (cerca de 145 de 250) a estar nos dois grupos: admitem agente entrando fora do portão e se declaram no controle. Isso traz a tese do erro confiante do agente para o nível da organização. O cálculo é aritmética sobre percentuais agregados e foi feito em Python; o texto o declara como cálculo da autora.

**Alerta de citação que deriva.** Um texto de notícias do *Journal of Medical Internet Research* (10 set. 2026) atribui à pesquisa da Wolters Kluwer um índice de 58% de uso de ferramentas gratuitas de propósito geral. O número não aparece no comunicado da empresa. Pode estar no relatório completo, que não li, ou ser uma deriva de citação. Ficou fora do artigo. Vale como tema de texto futuro: o mesmo levantamento circula como 17%, quase 20% e 58%.

**Decisão:** aprofundado. O parágrafo único virou três, com as duas pesquisas lado a lado e a sobreposição como ponte para a tese.

### 1.7 Comparação entre documentos de naturezas diferentes

Comparar lei, contrato e produto pela mesma grade é legítimo, desde que o texto reconheça que cada um tem um instrumento de força diferente (poder de polícia, cláusula contratual, controle técnico). A tabela da v3 deixa isso visível na coluna de consequência. Um parágrafo explícito sobre "três tipos de força: a do Estado, a do contrato e a do código" seria uma boa adição, com uma referência a Lawrence Lessig (*Code*, 1999), que propôs lei, normas sociais, mercado e arquitetura como as quatro forças que regulam comportamento. **Verificar antes de usar.**

### 1.8 Lacunas de verificação que permanecem

- Células "não examinado" da tabela (prazo e consequência no CFM, na Joint Commission e no CNE).
- Se o Greenlight incorpora relato de quem opera, além de documentos e rastros.
- Passagem sobre canto: **resolvido na v4**, reescrita como experiência própria em primeira pessoa. Confira se a descrição (a voz soando por dentro do crânio, a percepção pela gravação ou por quem ensina) corresponde à sua experiência e ajuste os detalhes.

---

## 2. Implicação estratégica

### 2.1 O texto não dizia quem paga a conta

A v2 termina com uma pergunta ao leitor, mas não diz o que acontece com quem não a faz. Três consequências estavam implícitas nos dados:

1. **A responsabilidade desce sem desenho.** Greenlight torna autor quem aprova a regra; o CFM obriga o médico. A conta do erro confiante tende a cair em quem está mais perto do agente, e ninguém desenhou isso.
2. **O conhecimento crítico não circula.** Quem sabe onde o agente erra com confiança é o operador. Nenhum dos seis documentos combina dever e endereço para essa pessoa. Esse é o achado mais forte do texto, e estava disperso.
3. **A regra mais rápida é privada.** Contrato de plataforma e direito sobre nome derrubaram um agente; a regulação pública não. Para quem constrói agentes, o risco imediato está no termo de uso de quem hospeda.

### 2.2 Faltava a decisão de segunda-feira

O leitor executivo precisa sair com uma ação. A v3 propõe três, com dono:

- **Conselho e CEO:** matriz de alçadas para regras de agente, nos moldes da alçada financeira, calibrada por reversibilidade e custo do pior caso.
- **Gestor:** inventário por portão; os dois parâmetros de ação antes da implantação e os dois de conhecimento por amostragem depois dela; canal interno com destinatário e prazo.
- **Usuário:** registro do erro confiante (situação, agente, erro, data).

### 2.3 Oportunidade não explorada: medir o erro confiante

A "quinta pergunta" pode virar métrica. A literatura de previsão mede calibração (a correspondência entre confiança declarada e acerto), por exemplo pelo escore de Brier. Uma empresa pode amostrar casos de fronteira, pedir ao agente o grau de confiança e comparar com a revisão humana. Isso daria ao gestor um número e ao artigo uma ponte para um texto seguinte. Fica como sugestão; não entrou na v3 para não alongar.

### 2.4 Conexão com o trabalho da autora

O texto usa o livro como régua, mas não conecta a quinta pergunta à prática de governança em empresa regulada (Stage-Gate, matriz de alçadas, controles de qualidade). Um parágrafo em primeira pessoa sobre como uma empresa farmacêutica já trata desvio de processo (registro, investigação, ação corretiva) daria ao leitor um modelo concreto de "canal com dever e endereço" que já existe em outro domínio. **Descartado pela autora:** risco de conflito com a Biolab.

---

## 3. Provocação executiva

### 3.1 A abertura estava no lugar errado

A v2 abria com Washington, que é o caso mais completo e menos surpreendente. A v3 abre com o Einstein: um agente derrubado por notificação de empresa privada e licenciadora de nome, enquanto a categoria segue. É começar pelo meio, como o skill recomenda, e coloca o leitor diante do paradoxo antes da tabela.

### 3.2 Frases-alavanca que estavam nos dados e não no texto

- "As regras chegam à ação e param na competência."
- "O conhecimento sobre onde o agente erra com confiança existe, e não tem por onde circular."
- "Se a resposta levar mais de uma semana, a empresa vive no regime voluntário sem ter escolhido viver nele."
- "A regra aplicada na chamada de ferramenta ouve se a nota saiu, mas não se saiu afinada."

### 3.3 Faltava o cruzamento polímata

O projeto pede uma hipótese vinda de outra área. A v3 traz duas, marcadas como extensão da autora:

- **Epistemologia (Polanyi):** a regra escrita captura o que se consegue dizer antes da operação; a fronteira de competência se aprende operando.
- **Pedagogia vocal:** o cantor desafinado precisa de ouvido de fora; o agente também, e o ouvido de fora é o operador.

As duas convergem no mesmo mecanismo, o que fortalece o argumento. **Risco:** duas metáforas seguidas podem soar decorativas. Se precisar cortar uma, corte Polanyi e mantenha o canto, que é mais seu.

### 3.4 Título

O título atual funciona. Alternativas mais provocativas, se quiser testar no assunto do e-mail:

- "Quem assina o erro confiante"
- "O ouvido de fora" (escolhido)
- "As regras chegam à ação e param na competência"
- "O agente que caiu por causa de um nome"

---

## 4. Voz e forma

- **Seções de tour.** A v2 percorria seis documentos em sequência, com densidade parecida, o que cansa. A tabela da v3 absorve a comparação e libera os parágrafos para interpretar.
- **Citações em inglês.** Reduzidas na revisão anterior; mantidas na v3 só as que carregam redação jurídica ("shall not be the sole means") ou o argumento ("evidence of how the agent performs").
- **Ressalvas.** Nove ressalvas do tipo "não encontrei/não sei" no corpo da v2. Na v3, parte migrou para a Nota de verificação e para a seção de objeções, o que deixa o corpo mais assertivo sem perder honestidade.
- **Negrito.** A seção "O que muda para quem lê" usa negrito só nos rótulos de público, nunca em frase-tese.
- **Lista.** Evitada no corpo do artigo; os públicos ficam em parágrafos com rótulo.
- **Travessões:** zero. **Molde "Não é X. É Y.":** zero.

---

## 5. Implicação na vida de cada leitor

| Leitor | O que o artigo muda | Decisão ou ação | Risco de ignorar |
|---|---|---|---|
| CEO e conselho | A responsabilidade pelo erro do agente está migrando para quem aprova a regra e para quem opera | Criar matriz de alçadas para regras de agente; perguntar ao conselho quantos agentes existem e quem assinou as regras | Responder por erro de um agente que ninguém na alta gestão sabia que existia |
| Gestor de área | Regras externas não vão dizer onde o agente erra com confiança | Inventário por portão; quatro parâmetros; amostra de casos de fronteira; canal interno com prazo | Descobrir o erro confiante pelo cliente, pelo regulador ou pela imprensa |
| Profissional regulado (médico, por exemplo) | O dever de avisar já existe e o endereço não | Registrar situação, agente, erro e data | Ter o dever sem ter como provar que o cumpriu |
| Usuário de IA no trabalho | É o ouvido de fora, e o que percebe é a informação que falta nas regras | Anotar onde o agente erra com confiança e levar ao gestor | Ver o mesmo erro se repetir porque ninguém soube dele |
| Estudante | O agente que usa com o próprio login não é coberto pelo padrão do provedor nem pelo parecer | Ler a política de integridade da instituição (art. 27 do parecer) | Responder sozinho por trabalho feito pelo agente |
| Quem constrói ou vende agentes | A regra mais rápida hoje é privada (termo de uso, direito de nome) | Mapear termos de uso das plataformas onde o agente opera | Sair do ar por notificação antes de qualquer lei |

---

## 6. O que mudou na v3 e o que depende de você

**Mudou:**
- Abertura pelo caso Einstein.
- Grade de quatro perguntas ancorada em Bovens, mais a quinta coluna da autora.
- Tabela comparativa dos seis documentos.
- Seção "Por que essa pergunta fica de fora", com Polanyi e o canto como hipóteses.
- Seção de objeções, incluindo NIST e AI Act como contraexemplos possíveis.
- Seção "O que muda para quem lê", por público.
- Fechamento com a quinta pergunta ampliada: quem percebe e para onde manda o aviso.

**Mudou na v4, a partir das decisões da autora:**
- Título "O ouvido de fora", com o conceito plantado no lede.
- Canto em primeira pessoa, como experiência de estudante.
- Uso fora do portão em três parágrafos: Imprivata (organização) e Wolters Kluwer (profissional), lado a lado, sem somar nem comparar tamanhos.
- Sobreposição mínima de 58% entre "sem aprovação" e "confiantes no controle" usada como ponte: a organização repete, em escala, o erro confiante do agente. Eco no parágrafo para CEO e conselho.
- Nota de verificação ampliada com os limites das duas pesquisas e a deriva do 58% atribuído à Wolters Kluwer.

**Ainda depende de você:**
1. Conferir os detalhes da passagem do canto contra a sua experiência.
2. Decidir se a deriva de citação (17%, quase 20%, 58% para a mesma pesquisa) vira nota de rodapé, parágrafo ou texto próprio da série.

## 7. Checklist de verificação antes de publicar

- [ ] Bovens (2007): referência completa e fidelidade da paráfrase.
- [ ] Polanyi: frase "sabemos mais do que conseguimos dizer" em *The Tacit Dimension* (1966); conferir edição.
- [ ] NIST AI RMF: se exige avaliação de desempenho fora do uso pretendido.
- [ ] AI Act, art. 15: se a exigência de acurácia e robustez alcança o erro fora do domínio.
- [ ] Fundamento jurídico das notificações contra o Einstein.
- [ ] Células "não examinado" da tabela (prazos e consequências no CFM, na Joint Commission e no CNE).
- [ ] Se o Greenlight aceita relato de operador como insumo de regra.
- [ ] Se for usar Lessig (*Code*, 1999), conferir as quatro forças.
- [ ] Imprivata: ler o relatório completo (PDF citado pela *Fierce Healthcare*) para a redação exata das perguntas do 72% e do 86%.
- [ ] Wolters Kluwer: ler o relatório completo para confirmar o percentual de uso (17% ou quase 20%) e se o 58% existe.
- [x] Passagem do canto ancorada em experiência própria.
- [x] Sobreposição mínima Imprivata (86% + 72% − 100% = 58%, cerca de 145 de 250) calculada em Python.
