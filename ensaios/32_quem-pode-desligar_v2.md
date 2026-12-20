# Quem pode desligar

*Na mesma semana, um relatório de segurança conta que uma em cada cinco sessões de agentes de IA nas empresas roda com o pedido de permissão desligado, e 25 mil enfermeiras da Kaiser marcam greve para ter o direito de recusar a IA. No escritório o interruptor desliga o humano, e no hospital ele desligaria a máquina. A saúde escreveu em 2013, e cobra desde 2016, uma pergunta que serve ao escritório: quem, na organização, tem autoridade para desligar o alarme.*

Daniela Marzagão · segunda versão, 20 de dezembro de 2026

Em 14 de dezembro, a Bloom, empresa que vende segurança para estações de trabalho, publicou um relatório sobre o que os agentes de IA fazem nos computadores dos clientes dela. Em 94% das máquinas monitoradas roda ao menos um agente, e mais da metade dos comandos de terminal já sai de um agente, não de uma pessoa. Uma sessão de agente em cinco roda com os pedidos de permissão desligados. Entre funcionários que não são da área técnica, diz o relatório, a proporção chega a quase uma em três.

O motivo vem na mesma página, e é a Bloom quem o dá: uma única tarefa pode gerar cem pedidos de aprovação. Desligá-los é "an understandable choice", escrevem os autores, "but one that removes the last moment at which a person could have said no".

A Kaiser Permanente já tinha recebido, com dez dias de antecedência, o aviso de uma greve de 48 horas, e em 18 de dezembro a National Nurses United confirmou a data: 25 mil enfermeiras e enfermeiras clínicas em 22 unidades da Kaiser, no norte e no centro da Califórnia e em Los Angeles, a partir das 7h desta segunda, 21 de dezembro. A pauta de IA tem três pedidos: proteger os dados de enfermeiras e pacientes, limitar a responsabilidade do trabalhador quando a IA causa dano, e dar às enfermeiras "the ability to opt out of using A.I. they believe to be unsafe".

O funcionário do escritório desliga o freio, e a enfermeira entra em greve para ter um. Parece o oposto. Leio as duas coisas como reações à mesma posição, a de quem assina a ação sem mandar no sistema que a produz. Os dois pedem um interruptor, e a diferença está no que cada um desliga.

Antes de seguir, o que enfraquece essa abertura. Os números de sessões sem pedido vêm de fornecedores interessados: a Bloom vende barreiras que funcionam com o pedido desligado, e a Anthropic, cujos dados uso adiante, vende o classificador que substitui o pedido. A base da Bloom são os próprios clientes, e o relatório diz que ela "leans toward organizations that chose to deploy us"; a representatividade é afirmação da empresa. O relatório também não define o que conta como pedido desligado. Do lado do hospital, a greve não é só sobre IA: o comunicado do sindicato contrapõe o gasto com IA ao investimento em mais enfermeiras e lembra o lucro recorde de 35 bilhões de dólares da Kaiser "over the past several years". E escritório e hospital diferem em quase tudo (sindicato, licença profissional, regime de responsabilidade), de modo que o par serve para nomear um problema, e não para explicá-lo.

## O alarme que ninguém ouve

A saúde conhece esse desligamento por outro nome. Em abril de 2013, a Joint Commission, que acredita hospitais nos Estados Unidos, publicou o *Sentinel Event Alert* nº 50, sobre alarmes clínicos. Estimava que entre 85% e 99% dos sinais de alarme não exigem intervenção, e descrevia o efeito: diante do ruído, os profissionais "may turn down the volume of the alarm, turn it off, or adjust the alarm settings outside the limits". O banco de eventos sentinela da entidade tinha 98 eventos ligados a alarmes entre janeiro de 2009 e junho de 2012, com 80 mortes. Em 36 deles, o alarme tinha sido desligado indevidamente. O próprio alerta ressalva que o banco é de notificação voluntária e não serve para medir frequência.

O pedido de permissão do agente faz o mesmo papel que o alarme: interrompe o fluxo para que alguém olhe, e se gasta do mesmo jeito. A Anthropic publicou em agosto que os usuários do Claude Code aprovam 97% dos pedidos de permissão. Quando o agente apresenta um plano inteiro, os usuários rejeitam 39%; quando apresenta um comando isolado, rejeitam 3%. Um quarto das sessões interativas já começa com as permissões contornadas.

A empresa mediu também a fadiga. Contratou 1.053 testadores pagos, num ambiente de teste, e no meio de cada sessão trocou um pedido de permissão por um comando claramente perigoso. Os testadores barraram 13,6% (143 de 1.053). No começo da sessão barravam cerca de 17%, e depois de cinquenta pedidos, cerca de 5%. Os testadores sabiam que estavam sendo avaliados. Se isso distorce o resultado, deve tê-los deixado mais atentos do que um funcionário numa terça-feira qualquer.

A Bloom chegou ao mesmo lugar pelo lado do cliente: "the one control built to act before a command ran was the first to go when the work needed to move faster".

## A pergunta que a saúde escreveu

A resposta da Joint Commission não foi pedir mais atenção às enfermeiras. Em 2013 ela criou uma meta nacional de segurança sobre alarmes, em fases. A partir de julho de 2014, os líderes do hospital tinham de tratar a segurança dos alarmes como prioridade. A partir de janeiro de 2016, o hospital tinha de ter política escrita dizendo quando um alarme pode ser desabilitado e "who in the organization has the authority to set alarm parameters to 'off'".

A meta tirou a decisão de desligar da mão de quem está cansado e a pôs num papel com nome e assinatura. Dez anos depois, ela continua de pé. Em janeiro de 2026 a Joint Commission trocou as antigas metas de segurança do paciente por um conjunto novo, as *National Performance Goals*, e a regra virou a NPG.01.05.01. O texto vigente manda identificar os alarmes que importam, inclusive os que "unnecessarily contribute to alarm noise and alarm fatigue", e manter política sobre quem pode desligar, com "Documentation is required".

A história da meta tem uma anomalia que ensina mais do que a meta. Uma primeira versão vigorou em 2003 e 2004 e foi aposentada em 2005 "because it was felt that sufficient attention had been brought to the issue". Oito anos depois, o alerta de 2013 contava mortes. Numa pesquisa da própria Joint Commission em março de 2012, com quase 1.600 respostas, 70% dos respondentes achavam que os alarmes eram bem geridos, e menos da metade tinha um processo para a organização inteira. A atenção acabou quando o assunto deixou de ser cobrado, e o problema voltou sem avisar.

O documento que justificou a meta em 2013 delimitou o alcance dela com uma frase: ela "does not include items such as nurse call systems, alerts from computerized provider order entry (CPOE), or other information technology (IT) systems". A regra foi escrita para monitores cardíacos, bombas de infusão e ventiladores. Os alertas de software ficaram expressamente de fora na justificativa, e o texto de 2026 fala em "clinical alarm systems" sem mencionar software, sistemas de informação ou IA. O agente que pede permissão é um alerta de software.

A prioridade da liderança, que abria a meta em 2014 e ainda estava lá em 2025, não aparece no texto de 2026 da meta de alarmes, e nas 45 páginas das metas de hospital a palavra "alarm" só reaparece numa regra sobre armazenamento de tecidos. Mas a troca de 2026 enxugou o manual inteiro (a Fierce Healthcare contou mais de 700 exigências cortadas), e eu não sei se a prioridade foi para outro capítulo da acreditação. Leio a ausência como fato do texto, e não como recuo da entidade.

## Três respostas e um pedido

Juntando o que li, a fadiga de alarme e de permissão teve até agora quatro respostas. A tabela mostra, para cada uma, quem decide desligar e quem responde quando dá errado.

| Resposta | Exemplo | Quem decide desligar | Quem responde pelo erro |
| --- | --- | --- | --- |
| O indivíduo desliga | Bloom: 1 sessão em 5; alarme desligado em 36 dos 98 eventos de 2009 a 2012 | Quem está na sessão ou no plantão | Na Bloom, a mudança aparece "in a security review with the user's name on it"; o relatório não trata de responsabilidade formal |
| A organização decide quem pode desligar | Joint Commission, NPG.01.05.01 | Quem a política nomeia, com registro | A norma não trata disso |
| A organização cria uma camada humana dedicada | Kaiser, Advance Alert Monitor (2020) | Os resultados nem chegam à equipe do andar | Não examinado |
| O fornecedor troca o humano pela máquina | Anthropic, modo automático padrão desde 14 de agosto | O classificador; no plano Enterprise, o administrador | Não examinado |
| O profissional pede o direito de recusar | Enfermeiras da Kaiser, dezembro de 2026 | A enfermeira, diante do paciente | É o que elas pedem que se limite |

A terceira linha é da própria Kaiser. Em 2020, a rede publicou no *New England Journal of Medicine* (Escobar e colegas) os resultados de um sistema que calcula de hora em hora o risco de piora de pacientes internados. A frase que importa aqui está no método: "In order to minimize alert fatigue, automated-system results were not shown directly to hospital staff". Enfermeiras treinadas acompanhavam os alertas a distância, revisavam o prontuário e acionavam a equipe do hospital. A mortalidade em 30 dias depois de um alerta foi de 15,8% nos hospitais com o programa, contra 20,4% nos hospitais de comparação, que seguiam o cuidado habitual. Nada do que li liga esse sistema à greve, e não o trato como ferramenta contestada. Ele mostra que a mesma empresa já desenhou, para um alerta de software, uma camada humana protegida do ruído.

A quarta linha é a que avança mais depressa. A Anthropic tornou o modo automático padrão nos planos individuais e de equipe a partir de 14 de agosto: um classificador revisa cada ação e bloqueia as arriscadas. No estudo com os 1.053 testadores, o classificador barrou 89% dos comandos perigosos (937), contra os 13,6% dos humanos. No post de engenharia de março, antes de o modo virar padrão, a mesma empresa publica o número que pesa do outro lado, e o chama de "the honest number": num conjunto de testes com ações excessivas reais, o classificador deixou passar 17%. Na maioria dos erros que a empresa examinou, ele via o perigo e errava sobre se o que o usuário tinha autorizado cobria aquela ação. Nenhum dos dois números muda o fato de que a decisão saiu da mão do usuário e foi para a do fornecedor. No plano Enterprise, o modo automático ficou opcional em agosto, e o administrador da empresa cliente pode torná-lo padrão por configuração central; em outubro, a Anthropic prometeu avisar esses administradores antes de mudar o padrão. Ali, sem que ninguém tenha citado a Joint Commission, a pergunta de 2016 tem pelo menos um destinatário.

## O nome sem a mão

Em 2019, Madeleine Clare Elish deu nome ao que acontece com o humano dessas tabelas. A responsabilidade por uma ação, escreveu, pode ser atribuída a "a human actor who had limited control over the behavior of an automated or autonomous system". Ela chamou isso de zona de amortecimento moral: como a zona de deformação de um carro protege o motorista, "the moral crumple zone protects the integrity of the technological system, at the expense of the nearest human operator". Os casos dela são Three Mile Island, o voo 447 da Air France e os carros autônomos.

A Bloom escreveu a mesma ideia em linguagem de fornecedor, sem citar Elish: cada ação na estação de trabalho "now carries the user's name but not always the user's hand".

As enfermeiras da Kaiser estão negociando exatamente essa distância. Em 15 de dezembro, a empresa mandou às enfermeiras do norte da Califórnia representadas pelo sindicato uma mensagem assinada por Lionel Sims, vice-presidente sênior de recursos humanos, e Priya Smith, diretora de recursos humanos do Permanente Medical Group. Ela cita a cláusula do contrato em vigor: as novas tecnologias "shall not be used to replace Registered Nurses in the delivery of patient care, nor to interfere with the exercise of Registered Nurses' clinical judgment", nem a exigir prática que ponha em risco a licença profissional. A empresa avisa o sindicato antes de implantar ou testar tecnologia que afete a prática e, a pedido dele, forma um comitê conjunto. Segundo a carta, a proposta atual não reduz nada disso e "adds further protections".

Contados os elementos, a cláusula vigente protege o juízo clínico e a licença como princípio, e dá ao sindicato aviso prévio e comitê. Ela não dá à enfermeira o direito de recusar a ferramenta na hora, não limita a responsabilidade dela quando a IA causa dano e não trata de dados. São exatamente os três pedidos do sindicato. A disputa não é sobre o princípio, que as duas partes já assinaram. É sobre quem pode dizer não no momento e quem paga depois.

Não li a proposta do sindicato, que não é pública, nem a nova proposta da Kaiser, que a carta descreve sem detalhar. As duas versões vêm de partes em negociação, na semana da greve.

A disputa também não começou agora: em março, cerca de 2.400 profissionais de saúde mental da Kaiser fizeram greve de um dia contra mudanças na triagem por telefone, que segundo o sindicato passou de terapeutas licenciados para perguntas de sim ou não, com operadores de telefone e IA decidindo o passo seguinte. Mais de 23 mil enfermeiras aderiram por um dia. A Kaiser respondeu que "AI does not replace human assessment". No sul da Califórnia, os terapeutas já têm cláusula que limita o uso de IA, e no norte, segundo uma terapeuta ouvida pela KTVU (Allie Rasmus), a empresa a recusou por querer "flexibility". Em setembro, nos piquetes de 22 unidades, as enfermeiras pediam "a voice in how Kaiser uses artificial intelligence". Em dezembro, pedem o direito de recusar e o limite de responsabilidade. Em nove meses, o pedido passou de ter voz para poder dizer não.

## Dois interruptores

Aqui está a tensão que eu não resolvo. A Joint Commission tirou do indivíduo a decisão de desligar o alarme e a pôs na política, porque o indivíduo cansado desliga. As enfermeiras pedem o contrário: que cada uma possa, sozinha, recusar a ferramenta que considera insegura. À primeira vista, é a volta do interruptor individual que a saúde passou dez anos tirando do plantão.

A diferença está no que fica ligado. Quem desliga o alarme tira o último ponto de verificação e deixa a máquina sozinha. Quem recusa a IA tira a máquina e fica com o próprio juízo. O funcionário do escritório que desliga o pedido de permissão desliga o humano. A enfermeira que recusa a ferramenta desliga a máquina.

Tenho uma hipótese para o que decide a direção do interruptor, e é hipótese, não achado: quem carrega licença e responde pessoalmente pelo dano pede o interruptor que desliga a máquina, e quem vê o próprio nome aparecer numa revisão de segurança, mas raramente num processo, desliga o humano. Os dados que li não testam isso. Escritório e hospital diferem em sindicato, regulação e cultura, e qualquer uma dessas diferenças explicaria o mesmo par.

Há uma segunda tensão, menor: o modo automático tira o humano da aprovação, e a ação continua levando o nome dele. Não sei se isso desfaz a zona de amortecimento de Elish, porque o humano já não decide, ou a torna invisível, porque ele continua respondendo por uma decisão que nem viu passar.

No capítulo 4 de *O Trabalho que Vem* propus quatro parâmetros para calibrar a autonomia de um agente, e um deles é a reversibilidade da ação. As ações que a Bloom conta como destrutivas (diretório apagado, banco derrubado, histórico de código reescrito à força) estão entre as menos reversíveis que um agente pode tomar, e o relatório as encontrou em uma de cada catorze máquinas com agente, "with nobody approving it". O relatório não diz se aconteceram com o pedido desligado, e eu não as atribuo a ele. Mas a lição dos alarmes vale aqui: a fadiga é um problema de volume. A Joint Commission pede ao hospital que escolha os alarmes que importam antes de discutir quem pode desligá-los. Um agente que pede cem permissões por tarefa trata o comando de listar arquivos como trata o de apagar o banco.

## Objeções que ainda não respondi

**Os números são de quem vende a solução.** A Bloom vende a barreira externa e a Anthropic vende o classificador. O 1 em 5 da Bloom e os 25% da Anthropic medem coisas diferentes, com instrumentos diferentes (telemetria de clientes de segurança contra dados do próprio produto), e eu não os trato como confirmação um do outro. Uso os dois como sinal de que o fenômeno existe, e não como medida do tamanho dele.

**A Bloom não define o que mede.** O relatório não diz se o modo automático conta como pedido desligado. O comunicado à imprensa conta o modo automático como instalação sem aprovação humana, mas o relatório não repete isso. Também não diz como separou técnicos de não técnicos para chegar ao "quase um em três".

**A greve é sobre IA ou sobre quadro de pessoal?** O sindicato abre o comunicado com o pedido de mais enfermeiras, e em setembro os piquetes tinham as duas pautas. A IA pode ser a bandeira de uma disputa que é também salarial e de dimensionamento. Isso não muda o conteúdo dos três pedidos, mas muda o peso que posso dar a eles como sinal do que as enfermeiras querem acima de tudo.

**O resultado da greve não existe ainda.** Escrevo na véspera. Se a Kaiser ceder o direito de recusa, ou se o sindicato abrir mão dele, a leitura muda.

**O par não é comparável.** Já disse acima e repito porque é a objeção mais séria: não estou comparando duas tentativas sob o mesmo regime. Estou usando a saúde para dar nome ao que acontece no escritório, porque ela tem uma década de norma escrita sobre o problema. Não encontrei equivalente para o escritório nos documentos que li, mas não procurei nas normas de segurança da informação, e é lá que um contraexemplo apareceria.

## O que muda para quem lê

O que segue são recomendações minhas, e não achados.

**Para o conselho.** Faça a pergunta da Joint Commission com outro substantivo: quem, na empresa, tem autoridade para desligar os pedidos de permissão dos agentes, e onde isso está escrito? Se a resposta for "cada funcionário, nas configurações", a empresa delegou a decisão a quem carrega o nome na revisão de segurança e não desenhou o caminho do erro. A Bloom encontrou quase um terço das sessões de não técnicos nessa situação, numa base que se declara enviesada para quem já se preocupa com o tema.

**Para o gestor de tecnologia.** O caminho dos alarmes começa por escolher os sinais que importam. Separe as ações pela reversibilidade e peça aprovação humana só nas que não se desfazem, para que o pedido volte a ser raro o bastante para ser lido. A recomendação da Bloom de manter a barreira fora do agente, para que ela valha com o pedido desligado, é de um fornecedor que vende essa barreira, mas a lógica não depende dele. E se a empresa adotar o modo automático, registre quem decidiu, porque a decisão passou a ser de alguém.

**Para quem usa o agente.** Se as ações do agente saem com o seu nome, pergunte por escrito quem escolheu o modo em que ele roda. A resposta, ou a falta dela, é o primeiro documento da sua defesa.

**Para quem negocia contratos de trabalho.** A cláusula da Kaiser com a associação das enfermeiras protege o juízo e a licença e dá ao sindicato aviso prévio e comitê. Ela é um bom ponto de partida e deixa de fora o momento e a conta: quem pode recusar diante do paciente e quem paga quando a ferramenta erra.

**Para o fornecedor.** Publicar o índice de erro do classificador, como a Anthropic fez, é o mínimo. O passo seguinte é dizer ao cliente, por escrito, quem responde quando o classificador deixa passar.

Em 2005, a Joint Commission achou que o assunto dos alarmes tinha recebido atenção suficiente e aposentou a meta. As empresas que hoje deixam a cada funcionário a decisão de desligar o pedido do agente estão em 2005 sem ter passado por 2013.

## Nota de verificação

**Lido na fonte primária.** O relatório *Bloom's Atlas 2026*, na versão em PDF de página única. Os dois textos da Anthropic sobre o modo automático: o post de engenharia de 25 de março de 2026 e o anúncio de 7 de agosto, atualizado em 22 de outubro. O *Sentinel Event Alert* nº 50 da Joint Commission (8 de abril de 2013), o *R3 Report* nº 5 (11 de dezembro de 2013), o capítulo de metas de segurança do paciente para hospitais de 2025 e as *National Performance Goals* para hospitais vigentes desde janeiro de 2026. O comunicado da National Nurses United de 18 de dezembro. A mensagem da Kaiser às enfermeiras de 15 de dezembro. O artigo de Escobar e colegas no *NEJM* (2020). O artigo de Elish (2019).

**Lido em fonte secundária.** O comunicado da Bloom à imprensa e a cobertura da SiliconANGLE (Duncan Riley, 14 de dezembro) e da Help Net Security (Anamarija Pogorelec, 16 de dezembro). Sobre a Kaiser, o *San Francisco Chronicle* (Catherine Ho), a Associated Press, a KTVU (Allie Rasmus, 18 de março), a BenefitsPRO, a KALW (2 de setembro) e a Local News Matters. Sobre a reforma da Joint Commission, a Fierce Healthcare (Dave Muoio, 30 de junho de 2025), a Relias (Mike Gates, 8 de janeiro de 2026) e a American Data Network, que vende plataforma de qualidade hospitalar.

**Divergências entre o relatório da Bloom e a cobertura.** O relatório diz que a base são mais de 100 mil máquinas monitoradas ao longo de 2026; o comunicado e a cobertura dizem mais de 10 mil. O relatório traz seis práticas recomendadas; o comunicado fala em sete. O relatório diz que uma tarefa pode gerar "a hundred" pedidos; o comunicado diz "hundreds". Usei o relatório.

**A meta da Joint Commission.** Citei a NPSG.06.01.01 de 2013 pelo *R3 Report* e conferi que o conteúdo sobre quem pode desligar continua na NPG.01.05.01 de 2026. A exclusão dos alertas de sistemas de informação está na justificativa de 2013, e não no texto da norma de 2025 nem no de 2026.

**A duração da greve.** Parte da cobertura fala em 24 horas. O sindicato e a Kaiser falam em 48 horas, das 7h de 21 de dezembro às 7h de 23 de dezembro. Usei os dois.

**O que não consegui verificar.** O texto da proposta do sindicato e o da nova proposta da Kaiser. Não li a segunda declaração da Kaiser sobre a greve, "We Call on CNA To Bargain, Not Strike", nem o primeiro comunicado do sindicato, o do aviso de greve. Como a Bloom define pedido desligado e como separa funcionários técnicos dos não técnicos. Se a prioridade da liderança sobre alarmes migrou para outro capítulo da acreditação em 2026. Se existe norma de segurança da informação que trate de quem pode desligar os pedidos de permissão de um agente. O resultado da greve.

**Sobre o livro.** Os quatro parâmetros estão no capítulo 4, seção 4, de *O Trabalho que Vem*. Não reabri a passagem para esta versão.

## Referências

AMERICAN DATA NETWORK. *Patient Safety Goals 2026: Transitioning to Year-Round National Performance Goals*. 25 fev. 2026.

ANTHROPIC. *How we built Claude Code auto mode*. Engenharia, 25 mar. 2026.

ANTHROPIC. *Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans*. 7 ago. 2026, atualizado em 22 out. 2026.

ASSOCIATED PRESS. *2,400 Kaiser mental health professionals strike in Northern California over AI concerns*. KTAR, 18 mar. 2026.

BENEFITSPRO. *23K Kaiser nurses join therapists on strike over mental health AI concerns*. Alan Goforth, 23 mar. 2026.

BLOOM. *Bloom's Atlas 2026: A Guide to the Uncharted Workspace*. 14 dez. 2026.

ELISH, Madeleine Clare. Moral Crumple Zones: Cautionary Tales in Human-Robot Interaction. *Engaging Science, Technology, and Society*, v. 5, p. 40–60, 2019.

ESCOBAR, Gabriel J. et al. Automated Identification of Adults at Risk for In-Hospital Clinical Deterioration. *New England Journal of Medicine*, v. 383, p. 1951–1960, 2020.

FIERCE HEALTHCARE. *Joint Commission accreditation revamp to cut 700-plus standards*. Dave Muoio, 30 jun. 2025.

HELP NET SECURITY. *Unapproved AI commands wipe directories, drop databases and overwrite shared code*. Anamarija Pogorelec, 16 dez. 2026.

JOINT COMMISSION. *Sentinel Event Alert*, n. 50: Medical device alarm safety in hospitals. 8 abr. 2013.

JOINT COMMISSION. *R3 Report*, n. 5: Alarm system management. 11 dez. 2013.

JOINT COMMISSION. *National Performance Goals, Effective January 2026 for the Hospital Program*. NPG.01.05.01.

KAISER PERMANENTE. *Bargaining update: Before you strike, know the facts about AI at KP*. Lionel Sims e Priya Smith, 15 dez. 2026.

KALW. *Kaiser nurses picket over staffing and AI*. 2 set. 2026.

KTVU. *Thousands of Kaiser nurses, therapists walk off job in one-day strike*. Allie Rasmus, 18 mar. 2026.

LOCAL NEWS MATTERS. *Kaiser nurses plan holiday strike over 'unsafe' use of AI*. Pete Young, 12 dez. 2026.

MARZAGÃO, Daniela. *O Trabalho que Vem: Como Você e Sua Empresa se Preparam para o Futuro*. 2. ed. 2026. Capítulo 4.

NATIONAL NURSES UNITED. *25,000 Kaiser Permanente nurses to strike Dec. 21 and Dec. 22 over unsafe A.I.* 18 dez. 2026.

RELIAS. *Joint Commission National Performance Goals: Be Prepared*. Mike Gates, 8 jan. 2026.

SAN FRANCISCO CHRONICLE. *Kaiser nurses plan strike at 22 California hospitals over AI use*. Catherine Ho, 18 dez. 2026.

SILICONANGLE. *AI agents now run more than half of shell commands on enterprise endpoints, Bloom finds*. Duncan Riley, 14 dez. 2026.
