# Pauta do artigo 32: o alarme e a assinatura (título provisório)

Aberta em 20/12/2026. Ângulo descrito em `docs/varredura-32-13a20dez.md`, seção "Ângulo A + B".

## Tese de trabalho
O pedido de permissão do agente é um alarme. Na mesma semana, empregados o desligam em uma de cada cinco sessões (Bloom) e 25.000 enfermeiras param para poder recusar a IA (Kaiser). Os dois recusam o papel de freio que assina sem poder sobre o sistema: no escritório, a recusa é individual e silenciosa; no hospital, coletiva e escrita. A saúde já passou pelo primeiro caminho com os alarmes clínicos e, em 2014, pôs o problema na liderança.

## Fontes primárias a ler (prioridade)
1. Bloom, *Atlas: A Guide to the Uncharted Workspace* (14/12/2026). Sem link direto de download achado; comunicado em webdisclosure.com. Conferir base (10.000 ou 100.000 endpoints), definição de "prompts disabled", "1 em 14", "14% em produção", recorte de não técnicos.
2. National Nurses United, comunicado da greve de 21 e 22/12; proposta da CNA, se pública; resposta da Kaiser.
3. Joint Commission, Sentinel Event Alert nº 50 (8/4/2013): números e janelas (98 eventos, 80 mortes; FDA/MAUDE 566 mortes, jan. 2005 a jun. 2010).
4. Joint Commission, R3 Report nº 5 (dez. 2013), NPSG.06.01.01: elementos de desempenho (EP 1 a partir de 1/7/2014; quem pode desligar alarme e mudar parâmetro). Conferir a revisão vigente (regra 3.7).
5. Anthropic, posts sobre o modo automático do Claude Code: 93% (post de engenharia) e 97% (post que torna o modo padrão). Fornecedor; método do número a procurar.
6. Elish, *Moral Crumple Zones*, *Engaging Science, Technology, and Society* 5:40–60, 2019, DOI 10.17351/ests2019.260.
7. Kaiser, Advance Alert Monitor: comunicado de 11/11/2020 e estudo no NEJM (Escobar et al., 2020): análise horária, enfermeiras virtuais, equipe de resposta rápida.
8. SUNY: comunicado de 16/12 e resolução de 15/12; adendo "AI in Teaching and Learning".

## Riscos já nomeados
Par não comparável (1.1); fornecedor com base enviesada (2.15); parte interessada em negociação (1.4); greve depois do fechamento (1.20); hipótese "quem paga decide a direção da recusa" sem dado (1.17, 1.30).

## Primeira rodada: leitura do Arquivo 6 (20/12/2026)

**Não veio:** o relatório da Bloom. Li o comunicado (pago, publicado em webdisclosure/FinanceWire em 14/12), a Help Net Security (Anamarija Pogorelec, 16/12) e a SiliconANGLE (Duncan Riley, 14/12). Tudo o que segue sobre a Bloom é o que a empresa e a cobertura dizem do relatório.

### Bloom
- Mecanismo declarado pela própria empresa: "Because a single task can trigger hundreds of those requests, many people turn the prompts off, a setting Bloom also refers to as yolo mode." Uma sessão em cinco sem pedido; "nearly one in three" entre não técnicos (só na SiliconANGLE; no comunicado a frase está cortada na cópia).
- Uma de cada 14 máquinas com agente: diretório apagado, banco derrubado ou force-push sem aprovação. 10% das máquinas com agente: modo sem pedido e acesso a segredos. 14% alcançam produção (Kubernetes ou nuvem), quase metade delas sem pedido.
- Instalação de pacotes: "once auto mode is counted, more than four in five installs happen without a person approving them". **A Bloom conta o modo automático como ausência de aprovação humana.**
- Frase dos pesquisadores, na SiliconANGLE: cada ação na estação de trabalho "carries the user's name but not always the user's hand". É a zona de amortecimento moral na boca do fornecedor.
- Base: mais de 10.000 endpoints ao longo de 2026, só clientes da Bloom; a nota de método do próprio relatório diz que os números pendem para quem escolheu a Bloom (SiliconANGLE). A divergência de 100.000 vem de outra cobertura.
- Recomendações: barreira fora do agente, que continue valendo com o pedido desligado; "steer back to course instead of stopping the work"; explicar cada bloqueio ao empregado e dar um caminho para pedir acesso.

### Anthropic (fornecedor; vende a alternativa)
- Post de engenharia, 25/3/2026: "users accept 93% of them anyway"; fadiga de aprovação nomeada.
- Post de 7/8/2026 (atualizado em 22/10): aprovação de 97% dos pedidos; rejeição de 3% nos pedidos contra 39% nos planos; 25% das sessões interativas começam em modo sem permissão; 62% já usaram bypass ou "don't ask again".
- Estudo controlado, 1.053 testadores pagos via empresa de pesquisa, ambiente de teste, sabiam que eram avaliados: um pedido trocado por comando claramente perigoso foi barrado por 13,6% (143 de 1.053); o classificador barrou 89% (937). **Os humanos barravam cerca de 17% no começo da sessão e cerca de 5% depois de 50 pedidos.** É a fadiga medida dentro da sessão.
- Resposta: tirar a decisão do humano e pô-la num classificador, padrão desde 14/8 nos planos individuais e de equipe; opcional no Enterprise e na API.
- Comparação com a Bloom (20% contra 25% de sessões sem pedido): são instrumentos diferentes (telemetria de cliente de segurança contra dado do próprio produto), não triangulação (regras 2.1 e 3.5).

### Joint Commission
- Sentinel Event Alert nº 50, 8/4/2013: 85% a 99% dos sinais de alarme não exigem intervenção; "clinicians may turn down the volume of the alarm, turn it off, or adjust the alarm settings outside the limits"; 98 eventos de jan. 2009 a jun. 2012, 80 mortes; "alarm signals inappropriately turned off" em 36; fadiga de alarme como fator mais comum. Ressalva do próprio alerta: o banco é de notificação voluntária, não serve para frequência nem tendência. FDA/MAUDE: 566 mortes de jan. 2005 a jun. 2010, subnotificadas.
- Recomendação 9: a prioridade deve conduzir a adoção da tecnologia, "rather than allowing technology to drive the process".
- R3 Report nº 5, 11/12/2013, NPSG.06.01.01, vigente desde 1/1/2014: EP 1 (liderança, 1/7/2014); EP 3 (1/1/2016) exige política sobre quando o alarme pode ser desligado e **"who in the organization has the authority to set alarm parameters to 'off'"**.
- **Escopo:** a meta "does not include items such as nurse call systems, alerts from computerized provider order entry (CPOE), or other information technology (IT) systems". A regra da saúde parou exatamente no alerta de software (regra 1.13).
- **Anomalia:** uma meta sobre alarmes vigorou em 2003 e 2004 e foi aposentada em 2005 "because it was felt that sufficient attention had been brought to the issue". O problema voltou. Pesquisa de 2012: 70% achavam que os alarmes eram bem geridos, menos de 50% tinham processo para a organização inteira.
- Revisão vigente da NPSG.06.01.01 em 2026: não conferida (regra 3.7).

### Kaiser
- NNU, 18/12: greve das 7h de 21/12 às 7h de 23/12; 25.000 enfermeiras e enfermeiras clínicas em 22 unidades no norte e centro da Califórnia e em Los Angeles; negociação desde julho; pedidos: proteção de dados de enfermeiras e pacientes, limite à responsabilidade do trabalhador quando a IA causa dano, e "the ability to opt out of using A.I. they believe to be unsafe". O texto da proposta não é público.
- Kaiser (SF Chronicle, Catherine Ho): os princípios de que a IA não presta cuidado nem substitui o juízo clínico já estão no contrato; greve "irresponsible" nas festas e no pico respiratório.
- **Advance Alert Monitor** (Escobar et al., *NEJM* 383:1951–1960, 2020): escore horário; "In order to minimize alert fatigue, automated-system results were not shown directly to hospital staff"; enfermeiras treinadas monitoravam os alertas remotamente e acionavam a equipe de resposta rápida. Mortalidade em 30 dias após o alerta: 15,8% contra 20,4%. A Kaiser já desenhou, em 2020, uma camada humana dedicada contra a fadiga de alerta. **Nada do que li liga o AAM à greve**; não tratar como ferramenta contestada.

### Elish (2019)
- Definição citável: a responsabilidade é atribuída a "a human actor who had limited control over the behavior of an automated or autonomous system"; "the moral crumple zone protects the integrity of the technological system, at the expense of the nearest human operator". Conclusão: a retórica do "human in the loop" promete juízo humano disponível, e na prática controle e responsabilidade se desencontram. Casos: Three Mile Island, Air France 447, carros autônomos.

### SUNY
- Adendo (resolução de 15/12), texto lido: "AI detection tools or automated indicators alone shall not be sufficient evidence of academic misconduct. Decisions shall involve human review". Pilotos de tutor e orientação por IA voluntários. Mais 45 dias de consulta.

## Como a leitura muda a tese
1. A fadiga não é hipótese minha: a Bloom dá o mecanismo (centenas de pedidos por tarefa), a Anthropic mede a queda (17% para 5%) e a Joint Commission descreveu o mesmo com alarmes em 2013 (85% a 99% sem necessidade de intervenção).
2. Há pelo menos três respostas, e não duas: o indivíduo desliga (Bloom; alarme desligado em 36 dos 98 eventos); a organização decide quem pode desligar ou cria uma camada humana dedicada (NPSG EP 3; AAM da Kaiser); o fornecedor troca o humano por uma máquina (modo automático). As enfermeiras pedem uma quarta: o direito de recusar e não responder pelo dano. É o desencontro de Elish entre controle e responsabilidade, posto em cláusula.
3. Achado forte: a regra da saúde excluiu explicitamente os alertas de sistemas de informação. A lição dos alarmes não alcançou o software, e é no software que está o agente.
4. Tensão a nomear: o modo automático tira o humano da aprovação, mas a ação continua com o nome dele ("the user's name but not always the user's hand"). Não sei se isso desfaz a zona de amortecimento ou a torna invisível.
5. Defeater a pôr logo depois da abertura: os números de sessões sem pedido são de dois fornecedores com interesse (um vende a barreira externa, o outro o classificador).

## Relatório da Bloom lido (20/12/2026)
Arquivo: *Bloom's Atlas 2026: A Guide to the Uncharted Workspace* (capa: "Atlas 2026–2027"), PDF de página única exportado do Figma, criado em 14/12/2026. A extração de texto tem letras perdidas em alguns números; os valores abaixo foram reconstruídos pelo contexto e conferem com a cobertura.

**Divergências com o comunicado e a cobertura (regra 3.22):**
- Base: o relatório diz **mais de 100.000 endpoints** ("more than 100,000 enterprise endpoints protected by Bloom, across a range of sectors and measured throughout 2026"), mais de 1 milhão de sessões de agente e mais de 50 milhões de ações. O comunicado pago e a SiliconANGLE/Help Net dizem "more than 10,000". Usar o do relatório e registrar a deriva.
- Recomendações: o relatório tem **seis** práticas (checklist 01/06 a 06/06); o comunicado e a cobertura falam em sete.
- Pedidos por tarefa: "a single task can raise a hundred permission requests" (relatório); "hundreds" (comunicado).

**Método, nas palavras da Bloom:** dados anonimizados de clientes, ambiente da própria Bloom excluído; "it leans toward organizations that chose to deploy us, but its breadth across sectors and roles [...] makes it a reasonably representative view". A afirmação de representatividade é da Bloom.

**Definição de "permission prompts switched off":** o relatório não define. Não menciona modo automático, "yolo" nem regras de "não perguntar de novo". O comunicado, e não o relatório, diz que o modo automático conta como instalação sem aprovação. Não dá para saber se o 1 em 5 inclui o modo automático.

**Números confirmados:** 94% dos endpoints com ao menos um agente; mais da metade dos comandos de shell vindos de agente; 1 sessão em 5 com pedidos desligados, "nearly one in three among non-technical staff" (sem número exato e sem critério de separação); 1 em 14 endpoints com agente em que um agente apagou diretório, derrubou banco ou deu force-push "with nobody approving it"; 6,8% das sessões sem supervisão passaram por produção, controle de código ou nuvem; 10% dos endpoints com agente: agente com acesso a segredos rodou com permissões contornadas; 14% dos endpoints alcançaram Kubernetes ou nuvem de produção, quase metade com pedidos desligados; 1 instalação de pacote em 6 com aprovações desligadas; em 1 de cada 10 sessões que tocaram dados de produção, número de documento ou de cartão foi parar num prompt, arquivo local ou commit.

**O "1 em 14" não é ligado ao pedido desligado.** O texto diz "with nobody approving it", na mesma frase que o 1 em 5, sem cruzar os dois. A tese não pode dizer que as ações destrutivas aconteceram com o pedido desligado.

**Citações para o texto (relatório, não cobertura):**
- "every action now carries the user's name but not always the user's hand" (cap. 01, "The rise of AI").
- O pedido desligado é "an understandable choice when a single task can mean hundreds of approvals, but one that removes the last moment at which a person could have said no" (sumário do cap. 01; no guia de campo a mesma ideia vem com "a hundred").
- "the one control built to act before a command ran was the first to go when the work needed to move faster" (guia de campo, "Unsupervised AI").
- A mudança na nuvem "surfaces in a security review with the user's name on it".
- Prática 04: "Keep the session going; blocked users move to unsanctioned tools." Prática 03: barreiras "outside the agent so they hold with permission prompts off".
- Fecho: as equipes de segurança veem duas opções, liberar tudo ou travar "and watch productivity stall, until people route around the controls anyway".

**O que o relatório não diz:** quem responde pelo dano nas empresas monitoradas. A hipótese de quem arca com o erro continua pergunta.

**Efeito na tese:** a Bloom confirma o mecanismo da fadiga e a zona de amortecimento ("user's name", "surfaces with the user's name on it"). E diz, como a Joint Commission em 2013, que bloquear empurra o usuário para fora do controle: a prática 04 é o equivalente do alarme desligado.

## Links alternativos para o que falta (20/12/2026, busca; nada lido ainda)
- **Regra 3.7 pegou:** desde 1/1/2026 a Joint Commission substituiu as National Patient Safety Goals pelas National Performance Goals (Accreditation 360, mais de 700 requisitos cortados). A meta de alarmes virou **NPG.01.05.01**, segundo resumos (Relias, American Data Network; pingfatigue.com). A NPSG.06.01.01 que li é a de 2013 e não vige mais. Conferir no documento oficial: elementos de desempenho, se "who has the authority to set alarm parameters to 'off'" continua, e **se a exclusão dos alertas de sistemas de informação continua**. Candidatos: jointcommission.org/npgs e PDFs no digitalassets.jointcommission.org (9ca80055182b4274842a5780a94f2c82; 0e0ed74ecb53426c93fbcf9362ab003a). Último capítulo NPSG de hospital (2025): digitalassets 9be383450fc941df806b76c5fbdd9ae6.
- **Kaiser, lado da empresa (primária):** "Bargaining update: Before you strike, know the facts about AI at KP", no site de relações trabalhistas da Kaiser. Diz que a proposta atual não reduz proteções existentes.
- **Linha de base (regra 1.11):** em março de 2026, cerca de 2.400 profissionais de saúde mental da Kaiser fizeram greve por IA e cerca de 23.000 enfermeiras aderiram num dia de solidariedade (KTAR/AP, WTOP, BenefitsPRO, KTVU); protestos em setembro (KALW) e na reunião da AHA (Becker's). A greve de dezembro não é a primeira; a disputa por IA na Kaiser vem de pelo menos nove meses.
- **Duração divergente:** NNU e SF Chronicle dizem das 7h de 21/12 às 7h de 23/12; Local News Matters e outros dizem 24 horas. Usar a NNU.
- **Texto da proposta da CNA:** não encontrado em fonte pública. Fica como "não li".

## Arquivo 7 lido (20/12/2026)

### Joint Commission, metas vigentes
- *National Performance Goals, Effective January 2026 for the Hospital Program* (relatório gerado em 26/9/2025), **NPG.01.05.01**: "The hospital improves the safety of clinical alarm systems." EP 1: identificar os alarmes mais importantes (inclui "unnecessarily contribute to alarm noise and alarm fatigue"). EP 2: políticas que tratem, no mínimo, de quando o alarme pode ser desabilitado, quando os parâmetros podem mudar e **"who in the organization has the authority to set alarm parameters to 'off'"**; "Documentation is required." Versão para hospitais de acesso crítico com o mesmo conteúdo.
- **Mudança:** o elemento "leaders establish alarm system safety as a hospital priority" (EP 1 em 2014 e ainda em 2025) não está no texto da meta em 2026. Não sei se migrou para outro capítulo; não afirmar que a liderança saiu, só que a meta não a menciona.
- **Escopo:** a exclusão explícita de "alerts from computerized provider order entry (CPOE), or other information technology (IT) systems" está no R3 Report de 2013, que justificou a meta, e não no texto da norma em 2025 nem em 2026. O texto vigente fala em "clinical alarm systems" e não menciona software, sistemas de informação ou IA. **A frase do texto tem de ser a estreita (regra 1.14):** a regra foi escrita para alarmes de equipamento, a justificativa de 2013 excluiu os alertas de software de forma expressa, e o texto de 2026 continua sem falar deles.
- Justificativa de 2025 (NPSG.06.01.01): o excesso de sinais "tends to desensitize staff and cause them to miss or ignore alarm signals or even disable them"; "Universal solutions have yet to be identified".
- NPG.01.05.02 (nova numeração): o hospital reconhece e responde a mudanças no estado do paciente; não exige equipe de resposta rápida. Liga com o Advance Alert Monitor.

### Kaiser
- **Mensagem da Kaiser às enfermeiras, 15/12/2026** (Lionel Sims, vice-presidente sênior de RH, e Priya Smith, diretora de RH do Permanente Medical Group), primária. Cita a cláusula vigente do contrato com a CNA: as tecnologias "shall not be used to replace Registered Nurses in the delivery of patient care, nor to interfere with the exercise of Registered Nurses' clinical judgment, nor to undermine their ability to perform their professional responsibilities, nor to inhibit their ability to provide safe therapeutic and effective care, nor to require them to practice in any manner that places their professional nursing license in jeopardy." E: a empresa notifica o sindicato antes de implantar ou testar tecnologia que afete a prática, e a pedido do sindicato forma comitê conjunto para padrões operacionais. Diz que a proposta atual não reduz essas proteções e "adds further protections, strengthens the clinician's voice" (sem detalhar). Confirma aviso de greve de 48 horas e 12 acordos provisórios até 14/12.
- **Contagem elemento a elemento (regra 1.21):** a cláusula vigente já protege o juízo clínico e a licença como princípio, e dá ao sindicato aviso prévio e comitê. **Não dá** à enfermeira individual o direito de recusar a ferramenta no momento, **nem** limita a responsabilidade dela quando a IA causa dano, **nem** trata de dados. São exatamente os três pedidos da CNA. A disputa não é sobre o princípio; é sobre quem pode dizer não na hora e quem paga depois.
- **Março de 2026 (linha de base):** greve de um dia de cerca de 2.400 profissionais de saúde mental do NUHW, com adesão de mais de 23.000 enfermeiras da CNA (AP via KTAR; KTVU, Allie Rasmus, 18/3; BenefitsPRO). Motivo: triagem por telefone antes feita por terapeutas licenciados passou a perguntas de sim ou não, com operadores e IA decidindo o passo seguinte (segundo o sindicato); a Kaiser nega que a IA substitua avaliação humana. Terapeutas do sul da Califórnia já têm cláusula que limita a IA; segundo uma terapeuta, a Kaiser recusou a mesma cláusula no norte por querer "flexibility".
- Duração: a mensagem da Kaiser e a NNU confirmam 48 horas (7h de 21/12 às 7h de 23/12). Local News Matters: "from Dec. 21 to Dec. 23".

### Secundárias do Arquivo 7
- **Fierce Healthcare (Dave Muoio, 30/6/2025):** a reforma "Accreditation 360" cortou mais de 700 exigências; as metas de segurança viraram NPG no novo modelo. Dá o contexto da mudança de 2026: a meta de alarmes não foi enfraquecida isoladamente, todo o manual foi enxugado. Não usar como "a Joint Commission recuou nos alarmes" (regra 1.17: a causa é a mesma para o manual inteiro).
- **American Data Network** (vende plataforma de qualidade; regra 2.15) e **Relias (Mike Gates, 8/1/2026):** confirmam a vigência em 1/1/2026 e o número NPG.01.05.01. O texto da ADN menciona um *Patient Safety Structural Measure* que avalia se a liderança prioriza segurança, e um capítulo próprio de liderança (NPG.12). Hipótese para a segunda rodada: a prioridade da liderança saiu da meta de alarmes porque foi para um capítulo geral. Até conferir, o texto não diz que a liderança "saiu".
- **KALW (2/9/2026):** piquete informativo da CNA em 22 unidades; pedidos: quadro de pessoal e "a voice in how Kaiser uses artificial intelligence". Em setembro a pauta de IA era "voz"; em dezembro virou direito de recusa e limite de responsabilidade. A escalada da formulação é dado, e entra no texto.
