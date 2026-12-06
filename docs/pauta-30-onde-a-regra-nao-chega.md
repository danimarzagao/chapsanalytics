# Pauta 30: onde a regra não chega (recorte B)

Primeira rodada, 6/12/2026. Documento de projeto, não texto publicável. Varredura de 29/11 a 6/12 e busca extendida em saúde e educação; nada abaixo foi lido na fonte primária, salvo onde indicado.

## 1. Tese provisória

Quem escreve a regra do agente, como ela é feita cumprir e onde deixa de valer. Há quatro regimes, e cada um cobre a pista sancionada. O uso migra para a pista que o regime não alcança (regra 1.13).

| Regime | Quem escreve | Como cumpre | Onde não chega (a verificar) |
|---|---|---|---|
| Motor do fornecedor (AWS re:Invent, 1 a 4/12: Greenlight, gateway de orçamento do Bedrock, IAM para agentes) | fornecedor | engine fora do agente bloqueia a ação | só dentro da plataforma; maior parte em prévia |
| Contrato sindical (AFT/UFT com Anthropic em 10/11 e Microsoft em setembro; NYSNA em Nova York) | sindicato e empresa | AFT: obrigações vinculantes; NYSNA: "meet and discuss in good faith" | AFT cobre só o Claude for Teachers, não o claude.ai nem ferramentas de terceiros; NYSNA manda conversar, não bloqueia (Montefiore) |
| Norma profissional (CFM 2.454, em vigor desde 26/8; CNE/CP 15/2026, homologado em 10/11; lei de Washington, 11/6) | conselho ou estado | vigência e sanção | CFM: direito de desligar e dever de relatar, sem destinatário nem prazo (artigo 28); CNE e Washington: a verificar |
| Certificação (Joint Commission, 1/6; CHAI, 27/5) | acreditadora | voluntária | avalia a organização, não o produto nem o caso de uso; 72% com agentes sem aprovação (Imprivata, n=250, "ao menos ocasionalmente", fornecedor de identidade) |

Padrão a demonstrar, e não só afirmar: o agente do aluno no Canvas fica fora do acordo do professor (Einstein, fevereiro; agentes que não se identificam; a Perplexity resistiu); os agentes sem aprovação ficam fora da certificação; a cláusula de conversar vira disputa; o motor bloqueia, mas só no seu terreno.

## 2. Tensões e anomalias a nomear (regras 1.3 e 1.8)

- A regra do fornecedor é a mais dura e a mais estreita. A do contrato ou da lei é a mais larga e a mais branda.
- O livro diz que protocolo imposto de fora produz conformidade sem mudança (cap. 3 §8, cap. 1 §8), e o ensaio mostra regra dura como proteção. A evidência do livro é preliminar e a leitura para a organização é "leitura minha" da autora.
- O livro manda não esperar o marco regulatório (cap. 2 §7, cap. 3 §2). A regulação que existe tem buracos, o que reforça o argumento sem contradizê-lo.
- Anomalia: não achei incidente documentado de agente em fluxo clínico. Há pesquisa de fornecedor (Imprivata), consultoria (HIT Consultant) e alegação em processo (Mayo, negada). A frase do texto fica restrita à busca feita (regra 2.9).
- Montefiore: o sindicato atribui à IA a demissão de 12 enfermeiras de revisão de utilização, e o hospital contesta ("inaccurate and misleading"). Nenhuma das partes é neutra (regra 1.4).

## 3. Sobreposição com artigos anteriores

- Artigo 25 (o agente com crachá, SK Telecom): identidade e responsável por agente. **Evitar o ângulo "identidade"**; aqui a pergunta é o alcance.
- Artigo 28 (o ônus de quem avisa): CFM sem destinatário nem prazo; vigilância sem canal. Pode ser citado, não repetido.
- Artigo 29: regras escritas antes. O elo é o EDITH, que escreveu margem e desfecho, mas deixou o câncer de intervalo sem verba.
- Regra 1.16: o mesmo componente em casos separados. A credencial delegada aparece no PocketOS (token amplo em arquivo alheio), no Einstein (login do aluno no Canvas) e na Imprivata (17% acham suficiente o IAM atual). Candidata a observação própria do texto.

## 4. O livro (2ª edição, Google Doc de 15/10/2026, lido inteiro por agente; conferência pontual minha)

Numeração de capítulos e seções idêntica à da 1ª edição (9/6/2026). Mudaram títulos de seção e algum conteúdo.

- **Cap. 4 §4 é a "regra" do livro:** quatro parâmetros (especificidade do contexto, reversibilidade, frequência de casos de fronteira, custo de erro "do pior caso provável"). "Esses quatro parâmetros não produzem uma fórmula. Eles estruturam a conversa que o gestor precisa ter com cada processo." O aplicador é o gestor, por conversa. **Não há instância de enforcement nem escopo declarado.** O livro diz "custo de erro", não "custo do pior erro", e as pautas anteriores devem seguir o texto do livro.
- Cap. 6 §5 e §6: o mapa de fronteira é co-construído por sênior e júnior; "punição e auditoria ficam de fora".
- Cap. 3 §3, Traço 4: captura regulatória ("a regulação de IA no Brasil será moldada por quem tem mais acesso ao processo legislativo"). Cap. 2 §2: no cenário A, 210 parlamentares da Bancada Empresarial.
- Cap. 2 §7, Janela 1: PL 2338 e Diretiva UE; esperar a regulação estabilizar é perder dois anos.
- Cap. 3 §8 e cap. 1 §8: protocolo rígido imposto de fora custou caro no experimento; o que protege a formação é o engajamento de quem usa.
- Cap. 9 §5: 39% das empresas familiares brasileiras sem atividade com IA, "ou proibiam o uso" (PwC NextGen).
- Cap. 9 §6, Impl. 3: separar decisão de eficiência de decisão de capacidade é "problema de desenho de governança".
- **O livro não diz** (busca em 2ª edição: 0 ocorrências de shadow, sombra, sem autorização, crachá, credencial, escopo, via rápida, enforcement; "sindicato" aparece uma vez, como parceiro de transição no cenário A): quem escreve ou faz cumprir a regra de agentes; uso não sancionado; identidade de agente; saúde, setor público e escola como contextos regulados.
- **Errata:** a 2ª edição (texto de 15/10) já troca a frase dos call centers por Gartner (321 líderes) e trata Caosun e Aral como modelo teórico. **A frase "a maioria das organizações que investe em IA não está gerando retorno mensurável" (cap. 1 §5) continua no texto**; a correção proposta em 15/11 segue pendente. Conferir qual edição está à venda.

## 5. O que ler na fonte primária (ordem)

1. Padrão da AFT/UFT e os acordos com Anthropic e Microsoft (cláusula de escopo).
2. Cláusula de tecnologia do contrato do NYSNA.
3. Documentação oficial da AWS sobre Greenlight, gateway de orçamento e IAM para agentes, e o que está só em prévia (central: aboutamazon.com, re:Invent 2026).
4. Relatório da Imprivata (n=250, definição de "ao menos ocasionalmente", 17% e 37%).
5. Guia de revisão e orientação da Joint Commission e da CHAI.
6. HIT Consultant (reversibilidade e mapas de autoridade): contar os elementos contra os quatro parâmetros do livro (regra 1.21).
7. Texto do Parecer CNE/CP 15/2026 (pcp015_26.pdf) e a homologação de 10/11; Resolução CFM 2.454, art. 7 §2, art. 9 §2, art. 19.
8. Reportagem original do New York Times sobre agentes em cursos online (agosto): conferir quem recusou identificar o agente (os resumos citam só a Perplexity).
9. Lei de Washington (número do projeto), pautas Sindpd-SP e SINTTEC (propostas, não cláusulas assinadas).
10. Incidentes: PocketOS (abril) e Meta (março), com fonte primária.

## 6. Riscos

- Fonte de fornecedor (AWS, Imprivata, HIT Consultant, Fiddler): evidência sobre o presente do anúncio (regra 1.4).
- Cada célula da tabela é afirmação de ausência ("não chega") e exige o texto aberto (regra 2.9).
- "Lista bonita" (regra 1.3): a tabela só vira argumento se o padrão da migração for demonstrado com ao menos um caso por regime.
- Comparação EUA e Brasil: regimes diferentes (contrato, certificação e fornecedor nos EUA; conselho e parecer no Brasil). Dizer isso no texto, e não comparar como se fosse a mesma régua (regra 2.1).
