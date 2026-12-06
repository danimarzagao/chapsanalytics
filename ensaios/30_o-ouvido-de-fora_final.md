# O ouvido de fora

*VibeCoding em Contexto · versão 4 · Daniela Marzagão · rascunho de 6 de dezembro de 2026*

Seis documentos sobre agentes de IA, de uma lei estadual americana a um produto da AWS, respondem de modos diferentes a quatro perguntas: a quem a regra se aplica, a quem se reporta, em quanto tempo e com que consequência. Nenhum pergunta em que situações o agente erra sem perceber que erra. Quem percebe é o ouvido de fora, a pessoa que opera o agente, e nenhum dos seis lhe dá, ao mesmo tempo, o dever de avisar e um endereço para onde mandar o aviso.

---

## O agente que caiu por causa de um nome

Em março, a *Inside Higher Ed* (Kathryn Palmer) contou que o Einstein, vendido como agente capaz de completar cursos inteiros no Canvas, recebeu notificações de cessação da Instructure, dona do Canvas, e da CMG Worldwide, que licencia o nome, e saiu do ar. A reportagem não detalha o fundamento jurídico das notificações. Leio que nenhuma lei sobre IA foi necessária: bastaram a dona da plataforma e a dona de um nome.

A mesma reportagem registra que os alunos ainda podem usar outros agentes para automatizar as tarefas e que o agente do próprio Canvas não está equipado para impedir isso. Em agosto, o *Digital Trends* (Varun Mirchandani), a partir de reportagem do *New York Times*, relatou que educadores pediram que os agentes se identificassem, e a Perplexity respondeu que a exigência poria em risco a privacidade e a segurança do aluno. O *Times* testou ChatGPT, Gemini e Grammarly, e nenhum recusou escrever o trabalho inteiro.

O produto com marca caiu, e a categoria seguiu. Fui procurar as regras que deveriam alcançar o resto dela, e também as que alcançam agentes em saúde e dentro das empresas, para ver até onde cada uma chega.

## Quatro perguntas e uma coluna a mais

Mark Bovens descreve a prestação de contas como uma relação entre um ator e um fórum: o ator tem o dever de explicar a própria conduta, o fórum pode questionar e julgar, e o julgamento pode trazer consequência. Tirei daí quatro perguntas para ler cada documento: a quem a regra se aplica, a quem se reporta, em quanto tempo e com que consequência. A quinta coluna é minha, e não de Bovens: a regra trata do que o agente sabe?

| Documento | A quem se aplica | A quem se reporta | Em quanto tempo | Com que consequência | Trata do que o agente sabe? |
|---|---|---|---|---|---|
| Lei E2SSB 5395, Washington | Seguradora e terceiro que decide por ela | Comissário de seguros, por auditoria e relatório | Vigência em 11/6/2026; relatório até 1/10/2026; redação muda em 1/1/2027 | Nenhuma penalidade nova encontrada; vale a autoridade que o comissário já tinha | Não |
| Resolução CFM 2.454 | Médico | "Instâncias competentes", não definidas | Não definido | Não examinado | Não |
| Orientação Joint Commission e CHAI | Organização de saúde que adere | Organização independente (ex.: organizações de segurança do paciente) | Não examinado | Voluntário; a certificação avalia a organização, não o produto | Não |
| Padrão NAAI e Anthropic para escolas | Produtos educacionais do provedor, nos distritos que aderirem | AFT, com direito de revogar e de ser indenizada | Prazo "razoável conforme as circunstâncias" | Revogação da participação com anúncio público | Não; desliga funções de agente por padrão |
| Parecer CNE/CP 15/2026 | Instituições de ensino | Não examinado | Doze meses; vedações do art. 41 imediatas | Não examinado | Não trata do agente operado pelo aluno |
| AWS Greenlight (prévia) | Chamadas de ferramenta no AgentCore Gateway e no Strands Box | Ao cliente que aprova as regras | Antes da ação, de modo determinístico | Verificação da chamada contra a regra | Usa evidência de desempenho como critério; prova conformidade |

"Não examinado" quer dizer que fui atrás de outra coisa nesse documento, e não que ele seja omisso.

Washington é o caso mais completo nas três primeiras colunas. A lei está em vigor desde 11 de junho de 2026 (capítulo 157 das Leis do estado), passou por 48 a 1 no Senado e 94 a 0 na Câmara e diz que a IA "shall not be the sole means" de negar, atrasar ou modificar um serviço de saúde. A seguradora abre suas políticas à auditoria do comissário e informa, até 1º de outubro, que percentual das negativas teve ajuda de IA. Na quarta coluna, a lei é fraca: não encontrei penalidade nova no texto, e o próprio dispositivo diz que não pretende substituir a autoridade que o comissário já tinha. Ela também regula quem nega a autorização, e não quem a pede com um agente.

A Resolução CFM 2.454 e a orientação da Joint Commission com a Coalition for Health AI se espelham. O artigo 7º, § 2º, da resolução faz do médico responsável por "comunicar às instâncias competentes" falhas, riscos relevantes ou usos inadequados de IA, sem dizer quais são as instâncias nem o prazo. A Joint Commission recomenda relato confidencial e anonimizado a uma organização independente e defende o caráter voluntário como forma de evitar um peso regulatório que sufoque o setor. Na resolução brasileira o dever existe e o endereço falta; na orientação americana o endereço existe e o dever falta. Não encontrei número de relatos em nenhum dos dois regimes, então não sei qual deles produz mais aviso.

O guia de certificação da Joint Commission manda o revisor perguntar por qual portão cada ferramenta entrou, para separá-la do que chega como "shadow AI". Quanto uso entra fora do portão, não achei medida independente. Achei duas pesquisas encomendadas por fornecedores, que olham o problema de alturas diferentes.

A primeira olha a organização. A Imprivata, que vende controle de identidade, encomendou à Vanson Bourne uma pesquisa com 250 líderes americanos responsáveis por segurança de identidade ou estratégia de IA em hospitais e sistemas de saúde. Segundo o *TechInformed*, 72% relataram ferramentas ou agentes implantados sem aprovação formal de TI ao menos ocasionalmente, e 86% disseram estar razoavelmente confiantes de que conseguem controlar e governar plenamente as ações dos agentes. Como os dois percentuais somam 158%, pelo menos 58% da amostra, cerca de 145 pessoas, estão nos dois grupos ao mesmo tempo: admitem agente entrando fora do portão e se declaram no controle.

A segunda olha o profissional. A Wolters Kluwer Health, que vende apoio à decisão clínica, encomendou à CITE Research uma pesquisa on-line com 518 profissionais de saúde americanos em dezembro de 2025, metade assistenciais e metade administrativos. Segundo o comunicado da empresa, 40% já encontraram ferramentas de IA não autorizadas no trabalho, quase 20% admitem usá-las, e um em cada dez usou uma delas em cuidado direto ao paciente.

As duas pesquisas fazem perguntas diferentes a pessoas diferentes, então não as somo nem comparo os tamanhos. Servem para mostrar que o uso fora do portão existe nos dois andares, o da diretoria e o do plantão, e que no andar de cima ele convive com a sensação de controle.

O padrão de escolas tem a consequência mais clara da tabela. A AFT e a UFT o anunciaram em 10 de novembro como acordo vinculante com a Anthropic; no texto assinado, as partes são a National Academy for AI Instruction e a Anthropic, e a AFT aparece com o direito de revogar a participação do provedor e o de ser indenizada. O descumprimento passa por aviso, correção, escalada a representantes seniores e, no fim, revogação com anúncio público. O escopo, porém, são os produtos projetados e vendidos principalmente para educação: a definição exclui os de propósito geral, mesmo quando escolas os licenciam. O Princípio 4 manda desligar por padrão as funções de agente que agem em nome do aluno fora dos sistemas do provedor. Leio que a regra cobre o produto do provedor, e que o agente de terceiros que o aluno usa com o próprio login fica fora dela.

O Parecer CNE/CP 15/2026, homologado em despacho publicado no *Diário Oficial* de 11 de novembro, proíbe a IA na educação infantil, restringe o uso nas etapas seguintes e dá doze meses às instituições para se adequar. As vedações do artigo 41 valem desde já, e uma delas impede sanção acadêmica ou disciplinar fundada exclusivamente em detector de conteúdo gerado por IA. Zach Pendleton, arquiteto-chefe da Instructure, diz que perguntar a uma IA se algo veio de IA é receita para desastre e decepção. Procurei no texto inteiro do parecer um dispositivo sobre o agente operado pelo estudante: "agentes inteligentes" aparece três vezes, na definição geral, e "agente de IA" uma vez, no glossário. Nenhum artigo trata do aluno que entrega o próprio acesso a um agente.

O Greenlight é o único dos seis que age antes da ação. Em 1º de dezembro, Matt Wood, da AWS, escreveu que o cliente deve poder escolher quais decisões o agente toma sozinho e quais exigem aprovação humana, conforme as consequências da decisão e a evidência de como o agente se sai. Segundo a página do produto, o serviço rascunha regras a partir dos documentos do cliente e dos rastros do agente, e, depois da aprovação, verifica cada chamada de ferramenta contra elas, mesmo quando o agente decide errado. Isso desloca a autoria: o modelo rascunha, o cliente aprova, e quem aprova vira autor da regra. Os textos que li não dizem quem, dentro da empresa, deve ser essa pessoa.

## A pergunta que nenhuma faz

No capítulo 4 de *O Trabalho que Vem* propus quatro parâmetros para calibrar quanta autonomia dar a um agente: a especificidade do contexto, a reversibilidade das ações, a frequência de casos de fronteira e o custo do pior caso provável. Contei quantos aparecem em três textos dos últimos três meses. A reversibilidade é o eixo de Chase Hughes (*HIT Consultant*, 23 de setembro), que pergunta o que o sistema pode fazer que não possa ser desfeito. O custo aparece em Gleb Tsipursky (27 de outubro), que defende autoridade proporcional à consequência, e na AWS. A especificidade do contexto e a frequência de casos de fronteira não aparecem em nenhum dos três; o mais próximo é a "evidence of how the agent performs", da AWS, que é histórico de desempenho e não a frequência com que o agente sai do próprio domínio.

Trato a contagem como indício. São três textos, um de fornecedor e dois de opinião, a régua é o meu próprio livro e contei vocabulário, e não prática.

Os dois parâmetros que faltam são os que tratam do que o agente sabe; os dois presentes tratam do que a ação desfaz. No livro escrevi que o agente "executa com a mesma confiança dentro ou fora do seu domínio de competência". A *SiliconANGLE*, analisando a palestra de abertura do re:Invent, diz algo próximo sobre a AWS: o Greenlight prova que o agente ficou dentro das regras, não que fez bem o trabalho, e as regras valem o que valem as pessoas que as escrevem.

Juntando a tabela à contagem, as regras chegam à ação e param na competência. A reversibilidade de uma negativa de cobertura e o custo de um pagamento errado se conhecem no papel, antes da operação. Onde o agente erra com confiança só aparece operando.

## Por que essa pergunta fica de fora

Michael Polanyi escreveu que sabemos mais do que conseguimos dizer. Se a lógica dele estiver certa, uma regra escrita captura o que alguém conseguiu dizer antes da operação, e a fronteira de competência de um agente está entre as coisas que quem opera aprende sem conseguir formular de antemão. A regra não faz a pergunta porque, quando é escrita, ninguém ainda tem a resposta. A extensão do argumento de Polanyi aos agentes é minha.

Aprendi uma versão desse problema estudando canto. Quando desafino, quase nunca percebo enquanto canto: a voz soa por dentro do crânio, e o que ouço não é o que a sala ouve. Quem percebe é o ouvido de fora, o de quem me ensina, o do afinador ou o da gravação que escuto depois. Uma regra aplicada na chamada de ferramenta ouve se a nota saiu, mas não se saiu afinada.

No caso dos agentes, o ouvido de fora é quem opera: a enfermeira que revisa a negativa, o professor que lê o trabalho, o analista que confere o relatório antes de mandar ao diretor. Volte à tabela com essa pessoa em mente. O CFM a obriga a avisar e não diz para onde. A Joint Commission oferece para onde e não obriga. Washington manda a seguradora reportar o percentual de negativas com ajuda de IA, que mede uso, e não erro. O Greenlight aprende com documentos e rastros, e a página que li não fala em relato de quem opera. O conhecimento sobre onde o agente erra com confiança existe, e não tem por onde circular. As duas pesquisas sobre uso fora do portão sugerem que o problema se repete um andar acima: a organização que não sabe por onde o agente entrou e se declara no controle tem, em escala, o mesmo defeito que atribuo ao agente.

## Objeções que ainda não respondi

O Greenlight usa os rastros do agente para propor regras novas, e isso pode trazer a competência de volta pela porta dos fundos. Se os rastros incluírem os casos de fronteira, a regra passa a ver o que os meus parâmetros veem. Os textos não dizem se incluem.

Há marcos que talvez tratem de desempenho, como o NIST AI Risk Management Framework e o artigo 15 do AI Act europeu, sobre acurácia e robustez de sistemas de alto risco. Não li nenhum dos dois para este texto. [A VERIFICAR antes de publicar: se tratarem de desempenho fora do uso pretendido, a tese recua de "as regras" para "estas seis regras", e o título precisa acompanhar.]

Os seis documentos são os que li em uma semana, e não uma amostra escolhida por critério. Servem para mostrar que o padrão existe, e não para dizer quão comum ele é.

O livro traz uma ressalva contra mim. No capítulo 3 escrevi que impor protocolos "sem mudar a moldura mental subjacente tende a produzir conformidade sem mudança", e deixei claro que estender o experimento a organizações era leitura minha. O experimento tratava de colaboração em duplas, e não sei se o argumento vale para regras escritas para máquinas.

## O que muda para quem lê

**Para o CEO e o conselho.** Na lógica do Greenlight, quem aprova a regra vira autor dela; na do CFM, quem usa o agente responde pelo aviso. A responsabilidade está descendo para quem fica mais perto do agente sem que alguém tenha desenhado esse caminho. A empresa que tem matriz de alçadas para assinar um contrato precisa de outra para aprovar a regra de um agente, dizendo quem autoriza o quê, para qual agente, conforme a reversibilidade e o custo do pior caso. Leve uma pergunta para a próxima reunião de conselho: quantos agentes operam hoje na empresa, quantos entraram pelo portão e quem assinou as regras de cada um? Se a resposta levar mais de uma semana para chegar, a empresa vive no regime voluntário sem ter escolhido viver nele. E a sensação de controle da diretoria não serve como resposta, porque na pesquisa da Imprivata ela convive com o agente que entra fora do portão.

**Para o gestor.** O inventário começa pelo portão, e cada agente recebe os quatro parâmetros. Os dois de ação cabem numa planilha antes da implantação. Os dois de conhecimento só saem de uma amostra de casos de fronteira depois dela, revisada por quem opera. Ao lado disso, um canal interno com destinatário e prazo para o erro confiante, porque nenhum dos regimes externos que li define um. E a lição do parecer do CNE vale fora da escola: decisão sobre pessoas se apoia em evidência, e o veredito de um detector não basta como evidência.

**Para quem usa IA no trabalho ou no estudo.** Você é o ouvido de fora, e o que você percebe sobre onde o agente erra é a informação que falta nas regras. Anote a situação, o agente, o erro e a data. Se você é médico, o dever de avisar já existe, e o registro é o que você terá para mostrar quando a instância for definida. Se você é estudante, o agente a quem entrega o login age em seu nome, o padrão do provedor não o cobre e o parecer não trata dele; a resposta sobre quem responde pelo trabalho está na política de integridade da sua instituição, que o artigo 27 manda cada uma escrever.

**Para quem constrói ou vende agentes.** O Einstein sugere que, hoje, a regra mais rápida vem do contrato da plataforma e do direito sobre um nome. Leio que o risco de curto prazo de um agente que opera dentro do produto de outra empresa está no termo de uso dela antes de estar em qualquer lei.

## A quinta pergunta

Washington vai até onde escreveu: a quem a regra se aplica, a quem se reporta e em quanto tempo. O padrão de escolas vai até onde o produto do provedor vai. O Greenlight vai até a chamada de ferramenta, antes que a ação aconteça. O Einstein caiu por causa de um nome. Nenhum deles pergunta se o agente sabia o que estava fazendo. Quando você aprovar a próxima regra de um agente, seja a da ferramenta que a empresa comprou ou a do assistente que alguém instalou sem avisar, escreva ao lado dela a quinta pergunta: em que situações esse agente erra com confiança, quem percebe, e para onde essa pessoa manda o aviso?

---

## Nota de verificação

**Lido na fonte primária.** O texto promulgado da E2SSB 5395, de Washington (capítulo 157, Leis de 2026), e o relatório final do Senado, com a votação e a data de vigência. A Resolução CFM 2.454, de 11 de fevereiro de 2026, publicada no *Diário Oficial* de 27 de fevereiro. A orientação da Joint Commission e da CHAI sobre uso responsável de IA, o guia de revisão da certificação, de maio de 2026, e o comunicado de 1º de junho. O texto assinado do memorando de acordo do padrão de IA para escolas e o comunicado da AFT. O Parecer CNE/CP 15/2026 e o despacho de homologação. O blog da AWS (Matt Wood, 1º de dezembro), a página do Greenlight e a central de notícias do re:Invent. Os artigos de Chase Hughes e de Gleb Tsipursky no *HIT Consultant*. O comunicado da Imprivata de 15 de setembro. O comunicado da Wolters Kluwer Health de 22 de janeiro de 2026, com a nota de metodologia.

**Lido em reportagem.** *Inside Higher Ed*, 23 de março. *Digital Trends*, 13 de agosto, a partir do *New York Times*. *SiliconANGLE*, 2 de dezembro. *TechInformed*, 24 de setembro.

**O que não li.** A reportagem original do *New York Times*. Outras leis estaduais além da de Washington. Os playbooks da CHAI. O NIST AI RMF e o AI Act europeu, citados só como objeção.

**O que não consegui verificar.** O fundamento jurídico das notificações contra o Einstein. Se a lei de Washington alcança planos autofinanciados. Se o Greenlight funciona fora do AgentCore Gateway e do Strands Box, se os rastros incluem casos de fronteira e se aceita relato de quem opera. Quem deve aprovar as regras que o Greenlight propõe. A data de assinatura do padrão de escolas (usei a do anúncio, 10 de novembro). As células "não examinado" da tabela.

**Sobre o livro.** Em *O Trabalho que Vem* (Marzagão, 2026), os quatro parâmetros e a frase sobre a confiança do agente estão no capítulo 4, seção 4, e a passagem sobre protocolos no capítulo 3, seção 8, conferidas na segunda edição.

**Sobre os números de uso fora do portão.** As duas pesquisas são de fornecedores com interesse no tema: a Imprivata vende controle de identidade, e a Wolters Kluwer vende ferramentas clínicas aprovadas. Nenhuma divulga a redação exata das perguntas nem margem de erro nos textos que li. O 86% da Imprivata aparece com redações diferentes conforme o veículo; usei a do *TechInformed*. A sobreposição mínima de 58% é cálculo meu sobre os dois percentuais, e não um dado da pesquisa. A Wolters Kluwer fala em "quase 20%" no comunicado e em 17% num texto de análise publicado no mesmo dia; usei o comunicado. Um texto de notícias do *Journal of Medical Internet Research* atribui à mesma pesquisa um índice de 58% de uso de ferramentas gratuitas de propósito geral, que não encontrei no comunicado e por isso deixei de fora. Encontrei também um levantamento acadêmico da Universidade do Arizona sobre uso de ferramentas não institucionais por clínicos, que não usei: teve 44 respostas e taxa de resposta estimada em 2,2%.

**Sobre as citações.** Traduções e paráfrases dos trechos em inglês são minhas. Mantive em inglês só as expressões curtas cuja redação importa para o argumento.

**Leituras minhas, e não dos documentos.** A grade de quatro perguntas adaptada de Bovens e a quinta coluna. Que nenhuma lei sobre IA foi necessária no caso Einstein. Que o padrão de escolas cobre o produto do provedor e não o agente de terceiros. A extensão de Polanyi aos agentes. A passagem sobre o canto é experiência minha de estudante, e não afirmação sobre percepção vocal em geral. A leitura de que a organização confiante repete o defeito do agente. A afirmação de que o conhecimento sobre o erro confiante não tem por onde circular vale para os seis documentos da tabela.

## Referências

AMAZON WEB SERVICES. *AWS Greenlight*. Página do produto, dez. 2026.

BOVENS, Mark. Analysing and assessing accountability: a conceptual framework. *European Law Journal*, v. 13, n. 4, 2007. [conferir paginação]

BRASIL. Conselho Nacional de Educação. *Parecer CNE/CP nº 15/2026*. Homologação no *Diário Oficial da União* de 11 nov. 2026.

CONSELHO FEDERAL DE MEDICINA. *Resolução CFM nº 2.454, de 11 de fevereiro de 2026*. *Diário Oficial da União*, 27 fev. 2026.

DIGITAL TRENDS. *AI agents are sitting through students' online courses, and colleges are struggling to stop them*. Varun Mirchandani, 13 ago. 2026.

HUGHES, Chase W. *Healthcare AI governance: moving from data-sensitivity tiers to reversibility controls in agentic systems*. *HIT Consultant*, 23 set. 2026.

IMPRIVATA. *New Imprivata research finds 72% of healthcare organizations have AI tools or agents deployed without formal IT approval*. Comunicado, 15 set. 2026.

INSIDE HIGHER ED. *Canvas unrolls AI teaching agent*. Kathryn Palmer, 23 mar. 2026.

JOINT COMMISSION; COALITION FOR HEALTH AI. *The Responsible Use of AI in Healthcare (RUAIH) guidance*. 2025.

JOINT COMMISSION. *Responsible Use of Artificial Intelligence in Health Care Certification Review Process Guide*. Maio 2026.

MARZAGÃO, Daniela. *O Trabalho que Vem: Como Você e Sua Empresa se Preparam para o Futuro*. 2. ed. 2026.

NATIONAL ACADEMY FOR AI INSTRUCTION; ANTHROPIC, PBC. *AI Safety & Privacy Standard for Schools: Memorandum of Agreement*. Versão 1.0, set. 2026.

POLANYI, Michael. *The Tacit Dimension*. 1966. [conferir edição; *Personal Knowledge*, de 1958, está nos arquivos do projeto]

SILICONANGLE. *Proof beats promises: five takeaways from Matt Garman's AWS re:Invent keynote*. 2 dez. 2026.

TECHINFORMED. *Report finds existing identity systems aren't built for healthcare AI agents*. Aman Gupta, 24 set. 2026.

TSIPURSKY, Gleb. *Why hospitals need authority maps for AI agents*. *HIT Consultant*, 27 out. 2026.

WASHINGTON STATE LEGISLATURE. *E2SSB 5395*. Capítulo 157, Leis de 2026.

WOLTERS KLUWER HEALTH. *Wolters Kluwer survey finds broad presence of unsanctioned AI tools in hospitals and health systems*. Comunicado, 22 jan. 2026. Pesquisa on-line da CITE Research, dez. 2025, 518 profissionais.

WOOD, Matt. *AWS builds for more ambitious agents*. *AWS News Blog*, 1 dez. 2026.
