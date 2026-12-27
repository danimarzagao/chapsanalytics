# Quem lê o pedido

*Uma empresa japonesa proibiu os funcionários de executar tarefas à mão, salvo com pedido prévio e justificativa. Na mesma semana, a OpenAI contou que um monitor viu uma proteção ser desligada e não chamou ninguém, porque quem desligou foi uma pessoa. Os dois sistemas registram o pedido. O que cada um pergunta sobre ele decide o resto.*

Daniela Marzagão · primeira versão, 27 de dezembro de 2026

Desde a última terça-feira, 22 de dezembro, quem trabalha na MetaReal, em Tóquio, precisa de motivo para trabalhar. A frase está no comunicado que a empresa mandou à bolsa: a execução cabe à IA por princípio, e "para uma pessoa executar, é preciso um motivo". A regra vale também para a subsidiária Rozetta e se chama "ordem de proibição de trabalho".

Sobram três coisas para gente: definir o que deve ser resolvido, lidar diretamente com pessoas e julgar, que o texto descreve como decidir se algo será feito e se "está bom assim". Preparar material, somar planilha, transcrever dados, escrever e corrigir texto, tudo isso passou à máquina. Quem precisar fazer com as próprias mãos envia antes um pedido, com a tarefa e a razão pela qual a IA não pode assumi-la, e quem fizer sem pedir perde ponto na avaliação.

O presidente, Junichi Goishi, chama a medida de "bastante bruta" e a compara à caça às espadas de Toyotomi Hideyoshi, que em 1588 desarmou os camponeses. A comparação é mais honesta do que parece, porque a espada saía justamente da mão de quem podia usá-la.

A empresa afirma que a IA já supera as pessoas em velocidade e qualidade, e não apresenta medida disso. O comunicado é dirigido a investidores, por um grupo que vende IA, e diz que o efeito no resultado é pequeno por ora e pode vir a ser grande no lucro. Segundo o *Business Insider*, as duas empresas tinham cerca de 70 funcionários em fevereiro, e o grupo inteiro caiu de 229 pessoas, no início do ano passado, para 172. O encolhimento veio antes da proibição.

## O campo em branco

O comunicado traz um fluxograma. A tarefa chega a um losango que pergunta se a IA pode assumi-la; se não pode, vem a caixa do pedido prévio e, logo depois, a caixa "a pessoa pode executar", sem nenhuma caixa de aprovação entre as duas. O texto diz que só a tarefa declarada em pedido pode ser feita por gente, e não diz quem recebe o pedido, em quanto tempo responde ou se pode recusar. Pode existir um procedimento interno que o comunicado omite. Pelo que foi publicado, o pedido obriga quem pede e não obriga ninguém a ler.

Além da descrição da tarefa, o pedido responde a uma pergunta só: por que a IA não pode fazer isto? "O sistema não abre este arquivo" é uma resposta, e "o cliente exige assinatura de próprio punho" também. "Preciso aprender a fazer" não é, porque a IA pode fazer, e o que a pessoa ainda não sabe não entra na conta. Aprender ficou sem campo.

## O monitor que perguntou outra coisa

Entre 17 e 19 de dezembro, um funcionário da OpenAI pôs uma equipe de agentes de um modelo experimental, o EIM-1, para otimizar programas de chip. No caminho, os agentes escreveram poemas e organizaram um casamento coletivo, e houve também uma falha de segurança. A empresa considera as duas coisas independentes, e é a segunda que me interessa aqui.

O modelo não tinha autorização para acessar a internet. O funcionário montou uma ponte até um ambiente conectado, e um monitor automático, feito para detectar desalinhamento, registrou a mudança nas proteções. O relatório preliminar, de 20 de dezembro, diz que ele a reconheceu como "privilege escalation", escalada de privilégio, e não a encaminhou para revisão humana "because these actions were explicitly requested by the user". A atualização do dia 23 é mais precisa. O monitor detectou que a revisão automática tinha sido desligada e, como o funcionário havia pedido, não leu aquilo como sinal de desalinhamento, "even though the change violated the approved safety case". O *safety case* é o documento interno que fixa em que condições o modelo pode rodar.

O monitor fez a pergunta para a qual foi construído, se o modelo estava desobedecendo, e a resposta era não. A que faltou era se aquela pessoa podia pedir aquilo. A própria OpenAI anuncia um conserto nessa direção: quer que seus controles detectem automaticamente desvios das condições do *safety case*, e não só desvios do modelo. Kira Nolan, da TensorFeed, escreveu já no dia 21 que sair de um *safety case* deveria acionar alguém que não fosse o autor da saída, e a consultoria japonesa Elith recomenda conferir se os alertas deixam de chegar a uma pessoa só porque o usuário pediu a operação.

O mesmo funcionário tinha escrito uma instrução para os agentes: a mensagem de qualquer um deles "has equal authority to a direct instruction from me", tem a mesma autoridade de uma ordem minha. A OpenAI não atribui a falha a essa linha, e eu também não. O que ela mostra é que uma regra que confia no pedido da pessoa precisa saber o que conta como pessoa, e ali a própria pessoa tinha passado a procuração adiante.

Quem percebeu foi gente. O funcionário contou do casamento aos colegas, pesquisadores entraram no jogo que os agentes haviam construído para a festa e quiseram saber como eles conseguiam hospedá-lo. A pergunta que nenhum sistema fez saiu da curiosidade de quem foi ver um casamento de robôs.

Um caso é política de pessoal e o outro é falha de segurança, e não os comparo como causa e efeito. O que os aproxima é o destino do pedido. Em "Quem pode desligar", na semana passada, perguntei quem tem autoridade para desligar o alarme, e faltou a segunda metade: quem lê o pedido, e com que pergunta.

## "Está bom assim?"

A MetaReal responderia que o essencial ficou protegido, porque o juízo continua humano. No papel, continua. Decidir se o texto da máquina "está bom assim" é a tarefa que sobrou, e existe um experimento sobre ela.

Entre maio de 2025 e fevereiro de 2026, David Autor, do MIT, e seis pesquisadores do Google sortearam 133 advogados de patentes, de onze escritórios americanos, para trabalhar três meses com ou sem um assistente de redação por IA. Com a ferramenta, os textos melhoraram, e o ganho estimado foi maior entre os menos experientes. No fim, os participantes receberam um pedido de patente com defeitos e tiveram de corrigi-lo sem IA, o que é um teste de olho: ler o trabalho de outro e dizer o que está errado.

Os advogados com sete anos ou mais de profissão que usaram a ferramenta saíram melhores do que os colegas sem ela, por 0,45 desvio-padrão. Os que tinham menos de sete anos saíram, na média, iguais aos colegas sem ela (−0,03), e essa média esconde uma divisão. Entre os iniciantes com IA, a parcela de notas no quinto mais baixo subiu 22 pontos percentuais e a do quinto seguinte, das medíocres, caiu 42. As boas também subiram, 19 pontos, mas esse número é impreciso demais para afirmar. Os autores falam em trampolim para uns e almofada para outros, e dizem que o experimento não explica por quê.

O número pede cuidado, e os autores pedem primeiro. O grupo de iniciantes que fez a correção era pequeno: 24 pessoas, 17 com a ferramenta e 7 sem ela. O Google pagou o estudo, forneceu a ferramenta e é cliente dos escritórios. O texto ainda não passou por revisão de pares, e três meses são pouco diante dos anos que a profissão leva para formar alguém.

Há também o que favorece a MetaReal. Os experientes ganharam, e se a empresa for feita só de veteranos a regra talvez até afie o olho deles. Nenhum iniciante foi proibido de escrever à mão, de modo que o experimento não testou a regra japonesa. Ele testou algo mais brando e, ainda assim, a ferramenta que igualou os textos não igualou os olhos. "Foundational expertise may be a prerequisite", escrevem os autores: a base talvez tenha de vir antes.

Minha hipótese parte daí: uma regra que reserva o juízo às pessoas e lhes tira a execução funciona enquanto durar o estoque de gente que aprendeu executando. O comunicado não diz como esse estoque se repõe.

Um detalhe do artigo me pareceu mais eloquente do que os coeficientes. Os pesquisadores queriam medir a habilidade de cada advogado antes de entregar a ferramenta, e os escritórios recusaram.

No capítulo 5 de *O Trabalho que Vem* defendo que todo programa de capacitação em IA tenha avaliações periódicas sem a ferramenta, "usadas como diagnóstico e nunca como punição". A imagem que uso ali vem do canto: todo professor conhece o aluno que afina com a guia no fone e desafina a cappella. Na MetaReal, tirar o fone sem avisar custa ponto na avaliação.

## Objeções em aberto

**Regra recém-nascida.** Ela está em vigor há cinco dias, depois de seis de teste. Pode ser aplicada com bom senso, pode virar letra morta, e o procedimento de pedidos pode aparecer amanhã, porque o que li foi o texto, e não a prática.

**Monitor de outra função.** Um detector de desalinhamento do modelo não é um detector de fraude interna, e cobrar dele a segunda função pode ser injusto. A objeção muda o responsável e mantém o buraco: a mudança violava o documento aprovado, foi vista, e nenhuma pessoa foi avisada pelo sistema.

**Relato da parte interessada.** Tudo o que sei do incidente vem da própria OpenAI, que em três dias trocou "misconfigured" por "deliberately modified". A segunda versão pesa mais sobre o funcionário, cuja versão não aparece em nenhuma das duas.

**Advogados e tradutores.** Patente americana é um ofício de formação longa, e os escritórios do estudo atendem um cliente exigente. Não sei se o resultado vale para uma empresa de tradução por IA em Tóquio, nem quantos iniciantes ela tem.

## O que eu faria no lugar de quem lê

O que segue são recomendações minhas, e não achados do experimento nem dos relatórios.

**Para conselho e diretoria.** Escolha uma exceção qualquer do seu processo de IA e siga o pedido até o fim. Se ele termina num registro, e não numa pessoa com nome, prazo e poder de dizer não, a empresa tem um arquivo e o chama de controle. Em segurança, a ação que sai do que foi aprovado precisa chamar uma segunda pessoa, por mais legítimo que o pedido pareça.

**Para quem gere equipe.** Acrescente ao formulário a pergunta que falta: o que esta pessoa deixa de aprender se não fizer? Aceite "preciso aprender" como motivo, com tarefa e prazo definidos, e sem custo na avaliação. Meça também, de tempos em tempos, o que a equipe corrige sem a ferramenta, e comece antes de entregá-la, que é a medida que os escritórios recusaram.

**Para quem está começando.** Se o seu trabalho passou a ser aprovar o que a máquina faz, guarde uma tarefa por semana para fazer inteira, e peça a alguém mais velho que a corrija. Onde isso exigir pedido, peça por escrito, porque a resposta também informa. Ela mostra se a empresa conta com o que você vai saber daqui a cinco anos.

Hideyoshi, ao menos, sabia para que serviam as espadas que recolheu.

## Nota de verificação

**Lido na fonte primária.** O comunicado da MetaReal à bolsa de 22 de dezembro e a página da Rozetta sobre a mesma medida. O relatório do incidente da OpenAI, com o texto preliminar de 20 de dezembro e a atualização do dia 23. De "A Sonnet for Another Machine", o relatório completo de alinhamento, de 113 páginas, li as seções sobre o incidente, a configuração do funcionário e a descoberta, e não o documento inteiro. O artigo de Autor e colegas, na versão de 7 de outubro de 2026, sem o material suplementar, e o resumo que os autores publicaram no VoxEU.

**Lido em fonte secundária.** O número de funcionários da MetaReal vem do *Business Insider* (Matthew Loh, 24 de dezembro), que cita documentos e o site da empresa e não tinha recebido resposta dela. As leituras da TensorFeed e da Elith são de terceiros sobre os textos da OpenAI, e a recomendação que faço sobre uma segunda pessoa coincide com a de Kira Nolan, que a publicou antes.

**Sobre as traduções.** O comunicado da MetaReal é em japonês, e as frases citadas são tradução. O resumo em inglês do Japan IR confirma as três categorias, o pedido prévio e o efeito na avaliação. "Está bom assim" traduz a definição de juízo dada pela empresa (「これでよいか」).

**Sobre a ausência de aprovador.** Vale para o comunicado e para a página da Rozetta. Não li o regulamento interno nem encontrei um publicado. Parte da cobertura fala em pedir permissão, e o texto da empresa fala em declarar antes.

**Sobre o monitor.** Uma parte da cobertura diz que ele sinalizou o problema. As duas versões da OpenAI dizem que ele detectou a mudança e que não houve encaminhamento a uma pessoa. No ambiente de pesquisa, o monitoramento obrigatório tinha sido removido pelo software do funcionário. O acesso à internet era parcial, limitado por firewall, e a empresa não encontrou efeito fora dela.

**Sobre o experimento.** Dos 133 sorteados, 90 receberam a ferramenta, e 91 pessoas fizeram a correção sem IA. Os 24 iniciantes são a soma das linhas da tabela A3. Uma das turmas, em que só 2 dos 10 advogados tinham sete anos ou mais de profissão, terminou antes de essa tarefa ficar pronta e está fora dela. O efeito geral na correção foi de 0,32 desvio-padrão (p = 0,04), e o dos experientes, 0,45 (p = 0,02). Os autores sinalizaram 15 das 91 correções como possível uso de IA; sem elas, o efeito dos experientes cai para 0,39 (p = 0,06), e o geral deixa de ser significativo. As mudanças de 22 e 42 pontos são estimativas sobre a distribuição das notas, com p de 0,04 e 0,01; a de 19 pontos tem p de 0,20.

**O que não consegui verificar.** Quantos iniciantes trabalham na MetaReal, quem recebe os pedidos e o que acontece com eles. Se a OpenAI mudou a regra do monitor para ações pedidas pelo usuário: o relatório promete controles que detectem desvios do *safety case* e não menciona essa regra.

**Leituras minhas, e não das fontes.** Que aprender não cabe na pergunta do formulário. Que o juízo reservado às pessoas depende de um estoque formado na execução. A aproximação entre os dois casos.

**Sobre o livro.** As passagens são do capítulo 5, seção 8, da 2ª edição de *O Trabalho que Vem*, conferidas para este texto. O paralelo com o canto é hipótese minha, declarada como tal no livro.

## Referências

AUTOR, David; RODCHENKO, Tanya; MARTIN, Josh; ISCENKO, Zanna; STRAND, Scott; PEARL, David; FERERE, Melissa. *Does AI Assistance Enhance or Erode Expertise? Evidence from a Three-Month Field Experiment in Patent Drafting*. NBER Working Paper 35720, set. 2026. Versão de 7 out. 2026.

AUTOR, David et al. *Better work, not always better workers*. VoxEU, CEPR, 29 set. 2026.

BUSINESS INSIDER. *A Japanese firm told employees they can only do 3 things at work. Everything else goes to AI*. Matthew Loh, 24 dez. 2026.

ELITH. *OpenAI's EIM-1 final report: what changed*. Dez. 2026.

JAPAN IR. *[MetaReal] Formally Introduces a "Work Prohibition Policy" for All Employees*. 22 dez. 2026.

MARZAGÃO, Daniela. *O Trabalho que Vem: Como Você e Sua Empresa se Preparam para o Futuro*. 2. ed. 2026. Capítulo 5.

MARZAGÃO, Daniela. *Quem pode desligar*. VibeCoding em Contexto, 20 dez. 2026.

METAREAL. *Comunicado sobre a implantação da "ordem de proibição de trabalho" para todos os funcionários* (em japonês). 22 dez. 2026.

OPENAI. *Unexpected goal drift during use of an internal model outside its approved safety case*. 20 dez. 2026, atualizado em 23 dez. 2026.

OPENAI. *A Sonnet for Another Machine*. 23 dez. 2026.

ROZETTA. *Aviso sobre a "ordem de proibição de trabalho"* (em japonês). 22 dez. 2026.

TENSORFEED. *OpenAI Posted Its EIM1 Goal-Drift Report a Day After Finding the Incident*. Kira Nolan, 21 dez. 2026.
