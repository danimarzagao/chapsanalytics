# Onde a regra não chega

*Uma lei de Washington, um acordo com a Anthropic, um parecer do CNE e o motor de regras da AWS respondem de modos diferentes a três perguntas: a quem a regra se aplica, a quem se reporta e em quanto tempo. Todos deixam de fora o que o agente sabe e o que ele não sabe*

---

Em Washington, a lei E2SSB 5395 diz que a inteligência artificial "shall not be the sole means used to deny, delay, or modify health care services". O Senado a aprovou por 48 a 1, a Câmara por 94 a 0 e o Senado aceitou a emenda por 49 a 0, e a lei está em vigor desde 11 de junho de 2026 como capítulo 157 das Leis do estado. A seguradora que usa IA na autorização prévia deixa suas políticas "open to audit by the office of the insurance commissioner" e informa, até 1º de outubro de 2026, "the percentage of total denials that were aided by artificial intelligence".

A lei é estreita e não tem dente novo. Regula quem nega a autorização, e não quem a pede com um agente. Não encontrei penalidade nova no texto, e o próprio dispositivo diz que não pretende substituir a autoridade que o comissário de seguros já tinha. Mesmo assim é a regra mais completa que li esta semana, e o motivo cabe em três perguntas.

## Três perguntas

A primeira é a quem a regra se aplica, a segunda é a quem se reporta quando algo falha e a terceira é em quanto tempo. Washington responde às três por escrito: aplica-se à seguradora e ao terceiro que decide por ela, reporta-se ao comissário por auditoria e por relatório anual, e tem datas, a da vigência, a do relatório de outubro e uma segunda, 1º de janeiro de 2027, em que a redação muda.

A Resolução CFM 2.454, de 11 de fevereiro de 2026, responde a uma. O artigo 7º, § 2º, faz do médico responsável por "comunicar às instâncias competentes eventuais falhas, riscos relevantes ou usos inadequados" de IA. A norma não diz quais são as instâncias nem em quanto tempo o aviso deve chegar, e escrevi sobre isso em *O ônus de quem avisa*.

A orientação da Joint Commission com a Coalition for Health AI faz o contrário, com destinatário e sem dever. Recomenda "confidential, blinded reporting of AI-related safety events to an independent organization that can share information to the field", com as organizações de segurança do paciente como exemplo, e justifica a escolha: "Voluntary reporting will reduce the potential for stifling regulatory burden". A certificação que a Joint Commission lançou em 1º de junho de 2026 é voluntária e avalia a organização, não o produto. O guia de revisão manda o revisor perguntar, de cada ferramenta que acompanha, por qual portão ela entrou, "rather than 'shadow AI' adoption".

No Brasil o dever existe e o endereço falta. Nos Estados Unidos o endereço existe e o dever falta. Leio assim a diferença entre os dois documentos, e é só isso: não encontrei número de relatos de nenhum dos dois regimes, de modo que não sei qual deles produz mais aviso.

Quanto uso passa fora do portão, também não achei medida independente. A Imprivata, que vende controle de identidade, encomendou à Vanson Bourne uma pesquisa com 250 líderes de saúde americanos. Setenta e dois por cento relataram ferramentas ou agentes sem aprovação formal de TI, "at least occasionally", segundo o TechInformed, e o comunicado da empresa não define o termo nem traz a base de cada percentual.

## O objeto escolhido

O acordo que a AFT e a UFT anunciaram com a Anthropic em 10 de novembro de 2026 é chamado de vinculante. No texto assinado, as partes listadas são a National Academy for AI Instruction e a Anthropic, e a AFT aparece com direitos de revogar a participação do provedor no padrão e de ser indenizada. O padrão vale para os "AI Provider Educational Products", serviços "primarily designed and marketed for use by students, educators and administrators". A mesma definição exclui os produtos de propósito geral, "including products that may be licensed or used by educational entities but are not primarily designed for educational purposes". Só vale para o distrito que aderir.

O remédio por descumprimento passa por aviso, correção em prazo "reasonable under the circumstances", escalada a representantes seniores e, no fim, revogação da participação com anúncio público. O Princípio 4 manda que funções de agente "that take action on behalf of students outside of the boundary of the AI Provider's systems" venham desligadas por padrão. Leio que a regra trata das funções do produto do provedor. Um agente de terceiros que o aluno usa com o próprio login não é função desse produto.

O Parecer CNE/CP 15/2026, aprovado em 1º de setembro e homologado em despacho publicado no *Diário Oficial* de 11 de novembro, proíbe a IA para crianças da educação infantil e restringe as etapas seguintes, dá doze meses às instituições para se adequar e põe em vigor desde já as vedações do artigo 41, que não esperam o prazo. Uma delas é a "sanção acadêmica ou disciplinar fundada exclusivamente em resultado de ferramenta automatizada de detecção de conteúdo gerado por IA". Na educação superior, o artigo 27 manda cada instituição estabelecer "políticas e diretrizes próprias" de autoria e integridade acadêmica.

Procurei no texto inteiro do parecer um dispositivo sobre agente de IA operado pelo estudante. "Agentes inteligentes" aparece três vezes, na definição geral, e "Agente de IA" uma vez, no glossário. Nenhum artigo trata do aluno que entrega o próprio acesso a um agente.

Esse aluno existe. Em março, a *Inside Higher Ed* (Kathryn Palmer) contou que o Einstein, vendido como agente capaz de completar cursos no Canvas, recebeu notificações de cessação da Instructure e da CMG Worldwide, que licencia o nome, e saiu do ar. O mesmo texto registra que os alunos "still may be able to use other agentic AI tools to automate their coursework" e que o agente do próprio Canvas "isn't equipped to stop it". Em agosto, o *Digital Trends* (Varun Mirchandani), a partir de reportagem do *New York Times*, relatou que educadores pediram que os agentes se identificassem. A Perplexity respondeu que isso "would put the student's privacy and security at risk". O *Times* testou ChatGPT, Gemini e Grammarly, e nenhum recusou escrever o trabalho inteiro.

A regra que funcionou parou um produto com nome. A categoria seguiu. O parecer tira da instituição o detector como prova única, e Zach Pendleton, arquiteto-chefe da Instructure, diz que perguntar a uma IA se algo veio de IA "is a recipe for disaster and disappointment". Leio assim: a via rápida fecha o produto que tem marca, e a via lenta, a das ferramentas sem nome, não tem relógio.

## A ação e a competência

Em 1º de dezembro, Matt Wood, da AWS, escreveu que os clientes devem poder escolher "which decisions agents make independently and which require human approval, based on the consequences of the decision and the evidence of how the agent performs". O Greenlight está em prévia. A página do produto diz que ele "drafts rules from your documents and your agent's traces". Depois que o cliente aprova, o serviço verifica "every tool call against those rules deterministically". O blog acrescenta que a regra vale "even when the agent makes a wrong decision". Os pontos de aplicação que a página nomeia são o AgentCore Gateway e o Strands Box.

Isso desloca a autoria. O modelo rascunha, o cliente aprova, e quem aprova passa a ser o autor da regra. Os textos que li não dizem quem, dentro da empresa, deve fazer isso.

No capítulo 4 de *O Trabalho que Vem*, propus quatro parâmetros para calibrar quanta autonomia dar a um agente: a especificidade do contexto, a reversibilidade das ações, a frequência de casos de fronteira e o custo do pior caso provável. Contei quantos deles aparecem em três textos publicados nas últimas semanas. A reversibilidade é o eixo de Chase Hughes (*HIT Consultant*, 23 de setembro): "what can this system do that cannot be undone?". O custo está em Gleb Tsipursky (27 de outubro), "Make Authority Proportional to Consequence", e na AWS, "the consequences of the decision". A especificidade do contexto e a frequência de casos de fronteira não aparecem em nenhum dos três. O mais próximo é a "evidence of how the agent performs", da AWS, que é histórico de desempenho e não a frequência com que o agente cai fora do domínio.

São os dois parâmetros sobre o que o agente sabe. Os outros dois tratam do que a ação desfaz. No livro escrevi que o agente "executa com a mesma confiança dentro ou fora do seu domínio de competência". Uma regra aplicada na chamada de ferramenta enxerga a chamada. A *SiliconANGLE*, analisando a palestra de abertura, diz o mesmo da AWS: o Greenlight "can prove that an agent stayed within the rules. It can't prove the agent did the job well, and the rules are only as good as the people who write them".

A objeção é boa e é minha. O Greenlight aprende com os rastros do agente e propõe regras novas, o que pode trazer a competência de volta pela porta dos fundos. Se os rastros incluírem os casos de fronteira, a regra passa a ver o que os meus parâmetros veem. Os textos não dizem se incluem. Também não sei se três textos, um de fornecedor e dois de opinião, representam o que as empresas fazem. Contei vocabulário, e não prática.

Há uma ressalva contra mim no próprio livro. No capítulo 3 escrevi que impor protocolos "sem mudar a moldura mental subjacente tende a produzir conformidade sem mudança", e disse que a extensão do experimento a organizações era leitura minha. O experimento era sobre uma regra de colaboração em duplas, e não sobre uma regra para máquinas. Não sei se o argumento vale para o segundo caso.

Washington chega porque escreveu a quem se aplica, a quem se reporta e em quanto tempo. O Greenlight chega porque executa a regra antes que a ação aconteça. Nenhum dos dois pergunta se o agente sabia o que estava fazendo. Quando você aprovar a próxima regra de um agente, escreva ao lado dela uma quarta pergunta. Pode ser a regra da ferramenta que a empresa comprou ou a do assistente que alguém instalou sem avisar. A pergunta é em que situações esse agente erra com confiança, e quem fica sabendo quando isso acontece.

---

## Nota de verificação

**Lido na fonte primária.** O texto promulgado da E2SSB 5395, de Washington (capítulo 157, Leis de 2026), e o relatório final do Senado, com a votação e a data de vigência. A Resolução CFM 2.454, de 11 de fevereiro de 2026, publicada no *Diário Oficial* de 27 de fevereiro. A orientação da Joint Commission e da CHAI sobre uso responsável de IA, o guia de revisão da certificação, de maio de 2026, e o comunicado de 1º de junho. O texto assinado do memorando de acordo do padrão de IA para escolas, entre a National Academy for AI Instruction e a Anthropic, e o comunicado da AFT. O Parecer CNE/CP 15/2026, com o despacho de homologação publicado no *Diário Oficial* de 11 de novembro de 2026. O blog da AWS (Matt Wood, 1º de dezembro), a página do Greenlight e a central de notícias do re:Invent. Os artigos de Chase Hughes (23 de setembro) e de Gleb Tsipursky (27 de outubro) no *HIT Consultant*. O comunicado da Imprivata de 15 de setembro.

**Lido em reportagem.** *Inside Higher Ed*, 23 de março, sobre o Einstein e o Canvas. *Digital Trends*, 13 de agosto, a partir do *New York Times*. *SiliconANGLE*, 2 de dezembro, sobre a palestra de abertura da AWS. *TechInformed*, 24 de setembro, sobre a pesquisa da Imprivata.

**O que não li.** A reportagem original do *New York Times* sobre agentes em cursos on-line. O texto de qualquer outra lei estadual além da de Washington. Os playbooks da CHAI.

**O que não consegui verificar.** Se a lei de Washington alcança planos autofinanciados: o texto não os menciona, e a questão jurídica fica fora do que li. Se o Greenlight funciona fora do AgentCore Gateway e do Strands Box: a página não diz. Quem, na empresa, deve aprovar as regras que o Greenlight propõe. A data de assinatura do padrão: o texto que tenho não mostra datas legíveis, e usei a do anúncio da AFT, 10 de novembro. Deixei de fora o contrato dos enfermeiros de Nova York. O sindicato diz que protege contra IA "in all contracts for the first time", mas os contratos ficam na área de membros e os resumos que li divergem sobre o que a cláusula de tecnologia exige.

**Sobre o livro.** Em *O Trabalho que Vem* (Marzagão, 2026), os quatro parâmetros e a frase sobre a confiança do agente estão no capítulo 4, seção 4. A passagem sobre protocolos está no capítulo 3, seção 8. Reli as duas na segunda edição para este texto.

**Ressalvas que acompanham os números.** A pesquisa da Imprivata é de um fornecedor de controle de identidade, com 250 respondentes, e o advérbio "at least occasionally" vem do *TechInformed*, não do comunicado. O blog da AWS e a página do Greenlight são texto da empresa sobre um produto em prévia. A contagem dos quatro parâmetros é minha, feita sobre três textos de naturezas diferentes, e "não aparece" vale só para esses textos. A afirmação de que o parecer do CNE não trata do agente operado pelo estudante vale só para o texto que li. Não encontrei penalidade nova na lei de Washington. A leitura de que o padrão da Anthropic regula as funções do produto do provedor, e não o agente de terceiros usado pelo aluno, é minha. O experimento citado no capítulo 3 é preliminar e trata de colaboração em duplas.

---

## Referências

AMAZON. *2026 AWS re:Invent News Briefing: AI innovations, AWS news and launches*. Amazon, dez. 2026.

AMAZON WEB SERVICES. *AWS Greenlight*. Página do produto, dez. 2026.

BRASIL. Conselho Nacional de Educação. *Parecer CNE/CP nº 15/2026: diretrizes para a utilização da inteligência artificial na educação brasileira*. Despacho de homologação publicado no *Diário Oficial da União* de 11 nov. 2026.

CONSELHO FEDERAL DE MEDICINA. *Resolução CFM nº 2.454, de 11 de fevereiro de 2026*. Normatiza o uso da inteligência artificial na medicina. *Diário Oficial da União*, 27 fev. 2026.

DIGITAL TRENDS. *AI agents are sitting through students' online courses, and colleges are struggling to stop them*. Varun Mirchandani, 13 ago. 2026.

HUGHES, Chase W. *Healthcare AI governance: moving from data-sensitivity tiers to reversibility controls in agentic systems*. *HIT Consultant*, 23 set. 2026.

IMPRIVATA. *New Imprivata research finds 72% of healthcare organizations have AI tools or agents deployed without formal IT approval*. Comunicado, 15 set. 2026.

INSIDE HIGHER ED. *Canvas unrolls AI teaching agent*. Kathryn Palmer, 23 mar. 2026.

JOINT COMMISSION; COALITION FOR HEALTH AI. *The Responsible Use of AI in Healthcare (RUAIH) guidance*. 2025.

JOINT COMMISSION. *Responsible Use of Artificial Intelligence in Health Care Certification Review Process Guide*. Maio 2026.

JOINT COMMISSION. *Joint Commission releases first of its kind, exclusively designed for healthcare organizations, voluntary Responsible Use of AI in Healthcare certification*. Comunicado, 1 jun. 2026.

MARZAGÃO, Daniela. *O Trabalho que Vem: Como Você e Sua Empresa se Preparam para o Futuro*. 2. ed. 2026. Capítulos 3 e 4.

NATIONAL ACADEMY FOR AI INSTRUCTION; ANTHROPIC, PBC. *AI Safety & Privacy Standard for Schools: Memorandum of Agreement*. Versão 1.0, set. 2026. Anúncio da AFT e da UFT, 10 nov. 2026.

SILICONANGLE. *Proof beats promises: five takeaways from Matt Garman's AWS re:Invent keynote*. Atualizado em 2 dez. 2026.

TECHINFORMED. *Report finds existing identity systems aren't built for healthcare AI agents*. Aman Gupta, 24 set. 2026.

TSIPURSKY, Gleb. *Why hospitals need authority maps for AI agents*. *HIT Consultant*, 27 out. 2026.

WASHINGTON STATE LEGISLATURE. *E2SSB 5395: making improvements to transparency and accountability in the prior authorization determination process*. Capítulo 157, Leis de 2026. Relatório final do Senado.

WOOD, Matt. *AWS builds for more ambitious agents*. *AWS News Blog*, 1 dez. 2026.

---

*Este artigo integra a série VibeCoding em Contexto. A calibração de autonomia está no capítulo 4 de* O Trabalho que Vem*. O relato de falhas sem destinatário está em "O ônus de quem avisa".*
