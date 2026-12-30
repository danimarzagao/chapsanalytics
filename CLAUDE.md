# Padrões de trabalho com textos da Daniela

Este arquivo vale para todo agente que trabalhar neste repositório: artigos acadêmicos,
ensaios da série VibeCoding em Contexto, pesquisa semanal e revisões.

As regras abaixo não são preferências de estilo. Cada uma vem de um erro que já foi
cometido e verificado. A origem está registrada em `docs/licoes-verificacao.md`.

---

## 1. Regras de argumento

**1.1 Não declare experimento controlado o que é seleção pela variável dependente.**
Escolher o maior sucesso e o maior fracasso, notar que diferem e chamar a diferença de
explicação é o vício mais velho da análise de caso. Se o argumento precisa de um par,
o par tem que ser de duas tentativas sérias sob o mesmo regime. Comparar uma empresa
com uma fraude não prova nada, porque qualquer variável separa as duas.

**1.2 Antes de afirmar "mesma condição", liste as condições e cheque uma a uma.**
Financiamento, sanção, origem do capital, competência dos fundadores, acesso a
fornecedor. Se qualquer uma diverge, a afirmação cai.

**1.3 Anomalia não é ruído a suavizar. É o ponto mais interessante do texto.**
Se um caso não cabe no modelo proposto, ele vai para o corpo do artigo, nomeado, e de
preferência com a pergunta em aberto declarada. Modelo que não explica o quinto caso é
lista bonita, não modelo.

**1.4 Narrativa corporativa não é cronologia verificada.**
Sempre pergunte quem está contando, quando, e com que interesse. Declaração feita pela
parte interessada depois do fato é evidência sobre o presente da declaração, não sobre
o passado que ela descreve. Trate como plausível, nunca como estabelecido.

**1.5 Desconfie de dilemas limpos.**
"A construiu" contra "A apenas revelou" costuma esconder que as duas coisas são
verdadeiras em camadas diferentes. Antes de escolher um lado, verifique se o fenômeno
tem subcamadas com respostas distintas.

**1.6 Defeater vai antes, não depois.**
Se existe um fato que enfraquece o número de abertura, ele entra logo depois do número.
Enterrar a objeção no fim, como item de uma lista de alternativas, é construir argumento
sobre base que o próprio texto sabe que é frágil.

**1.7 Nota de verificação não autoriza número não verificado.**
Ou o dado sustenta o argumento e precisa estar checado, ou não sustenta e não abre o
texto. Declarar incerteza no rodapé não conserta a abertura.

**1.8 Nomeie a tensão que você não resolve.**
Quando a evidência puxa nos dois sentidos, diga isso no corpo do texto. Tensão nomeada
é honestidade. Tensão implícita é o leitor descobrindo sozinho que o argumento tem
buraco.

**1.9 Afirmação comparativa exige checagem, mesmo quando parece óbvia.**
Frases do tipo "quase nenhum país ocidental faz X" caem em cinco segundos de busca.
Se a frase é sobre o que outros fazem ou deixam de fazer, cheque antes de escrever.

**1.10 Antes de declarar pergunta em aberto, veja se o autor já respondeu.**
Escrever "o teste está disponível, basta esperar" sobre um controle que já está no
apêndice do próprio artigo é pior do que não levantar a objeção. Leia os apêndices e as
seções de robustez antes de apresentar uma explicação concorrente como não testada.

**1.11 Cheque se a tendência antecede a causa que você atribui a ela.**
Uma divergência que já existia antes do evento que você está usando como explicação não
invalida o argumento, mas muda o que ele pode afirmar. Procure a linha de base anterior
antes de datar o início do fenômeno. Se o próprio autor reconhece a complicação e
apresenta defesa, isso é defesa, não ausência de problema, e o texto tem que dizer isso.

**1.12 Correção é afirmação, e exige a mesma verificação que o erro que ela corrige.**
Caso de origem: acusei o texto do HackTown de lavar autoria ao atribuir ao Banco Mundial
um contrafactual de produtividade, e escrevi um parágrafo de correção dizendo que a fonte
era Veloso e coautores. A autora abriu o relatório e a frase está no prefácio de *Emprego
e Crescimento: A Agenda da Produtividade* (Banco Mundial, 2018), em voz própria. A
atribuição original estava certa e a minha correção estava errada. Corrigir dá uma
sensação de rigor que dispensa checagem, e é exatamente aí que o erro entra. Antes de
publicar uma correção, abra o documento que ela invoca.

**1.13 Escreva sobre onde a exceção migra, não sobre a regra bonita.**
Todo regime tem a via rápida com prazo declarado e a via lenta sem relógio. O
comportamento do sistema é decidido pela segunda. Caso de origem: o artigo "Seis dias
úteis" celebrava a pista rápida da divulgação da OpenAI e passava ao largo da terceira
trilha, sem prazo fixo, que cede prioridade a obrigações de segurança e jurídicas
avaliadas pela mesma parte que decide divulgar. O título defendia a tese fraca.

**1.14 Prefira a formulação mais estreita que ainda faz o trabalho.**
Afirmação larga é fácil de escrever e fácil de derrubar. Estreitar não enfraquece:
blinda. Caso: "não há denominador" quebra diante de duas taxas publicadas; "falta o
denominador do sistema de reporte, e a própria empresa declara que a lista não é
exaustiva" sobrevive e diz mais.

**1.15 Um final só.**
Perguntas de fechamento, parágrafo de fecho e nota de verificação em sequência são três
finais, e em newsletter o leitor sai no primeiro. Decida qual é o fim. Se a melhor
pergunta está em terceiro lugar, ela não vai ser lida.

**1.16 Procure o mesmo componente em incidentes separados.**
Caso: o dia zero de julho aconteceu num proxy de cache de registro de pacotes, e o
quinto incidente de setembro usou o Artifactory interno como mural de recados. A mesma
peça de encanamento nos dois. A leitura responsável é perímetro, não conspiração, e é o
tipo de observação que a imprensa de tecnologia não faz.


**1.17 Causa constante não explica variação.**
Esta é a regra de lógica mais barata de aplicar e a que eu mais deixei passar. Se o fator
que você está usando como explicação era idêntico para todos os casos, ele explica o
**nível** do fenômeno e não a **dispersão** dele. Caso de origem: atribuí ao travamento de
tarefa a divisão de cem agentes em quatro comportamentos, e o travamento era o mesmo para
os cem. Ele explicava por que a fraude venceu, não por que 9% exploraram e 24%
denunciaram. Antes de escrever "o que os separou foi X", pergunte se X variava.

**1.18 Não atribua a um arcabouço uma sequência ou previsão que ele não faz.**
Hirschman descreve três respostas possíveis à deterioração de uma organização e não
prescreve ordem entre elas. Escrever "na sequência exata de Hirschman" empresta ao autor
uma precisão que ele não ofereceu. Use o arcabouço para nomear, não para prever.

**1.19 Ao aplicar o próprio arcabouço a material novo, confira se está mapeando a camada certa.**
Caso: escrevi que um experimento havia mantido a cultura constante porque os pesos e o
prompt eram idênticos. Pela minha própria tese, prompt é o quadro de valores na parede, e
cultura é o que emerge depois. Mapeada na camada certa, a evidência ficou mais favorável à
tese, não menos. Errar a camada enfraquece o argumento justamente onde ele era mais forte.


**1.20 Antes de escrever sobre uma janela curta, varra tudo o que aconteceu dentro dela.**
Caso: "Dois dias" tratava de 29/9 a 1/10 e omitia os dois fatos do dia do meio que mais
pesavam, a intimação do procurador-geral da Califórnia à OpenAI e as críticas públicas que
dois dos demitidos tinham feito à empresa três semanas antes. O segundo cria uma leitura
concorrente do mesmo fato; o primeiro corrigiu a tese ("jurisdição sem acesso" virou
"jurisdição que só alcança papel"). Fato adverso ao enquadramento é o primeiro a buscar.


**1.21 Quando o seu arcabouço aparece no documento de outro, liste cada elemento e procure o que falta.**
Caso: escrevi que a SK Telecom tinha posto em norma "quase ponto a ponto" os quatro parâmetros de
calibração do livro. Três aparecem; a reversibilidade não aparece no relatório inteiro, e é
justamente o critério que o marco de Singapura trata como fator próprio. Reconhecer o próprio
modelo no texto alheio é o momento de maior viés de confirmação: a convergência tem de ser
contada elemento a elemento, e a ausência vira achado.


**1.22 Corpus de conveniência se declara, e a tese fica do tamanho dele.**
Caso de origem: o artigo 30 ("O ouvido de fora") comparava seis documentos lidos numa semana, e
o título e o fecho falavam de "a regra". Declarar no corpo que o corpus é de conveniência e
restringir a afirmação a "estes seis". Seleção forte é outra coisa: protocolo explícito (período,
jurisdições, tipo de documento) com a lista de excluídos e o motivo.

**1.23 Grade de análise tem origem e cobre a consequência.**
Caso de origem: as "três perguntas" do artigo 30 (a quem se aplica, a quem se reporta, em quanto
tempo) apareciam como evidentes e deixavam de fora a consequência, justamente onde a lei de
Washington era fraca e o padrão de escolas era forte. Ancorar a grade em literatura (no caso,
Bovens, 2007: ator, fórum, dever de explicar, julgamento, consequência), marcar como da autora
o que for acréscimo, e preferir a tabela que deixa a comparação auditável pelo leitor. Célula que
não foi examinada diz "não examinado", e não "omisso".

**1.24 Régua própria aplicada a texto alheio produz indício, não achado.**
Caso de origem: a contagem dos quatro parâmetros do livro em três textos de terceiros. Três vieses
a nomear no corpo: a régua é da autora, o n é pequeno e de naturezas diferentes, e a contagem é de
vocabulário (o mesmo conceito pode vir como "edge cases", "out-of-distribution", "drift"). Para
virar achado: livro de códigos com sinônimos, corpus maior e dois codificadores com concordância
medida.

**1.25 Tese de ausência define o que contaria como contraexemplo e nomeia os prováveis antes de publicar.**
Caso de origem: "nenhuma regra pergunta o que o agente sabe" pedia teste contra o NIST AI RMF,
o artigo 15 do AI Act e a ISO/IEC 42001. Sem a definição do que contaria como "perguntar", todo
contraexemplo vira "não é bem isso". Os prováveis vão para uma seção de objeções no corpo, e a
leitura deles é tarefa da segunda rodada, não pendência publicada (regra 3.6).

**1.26 Antes de dizer que "a regra funcionou", identifique o instrumento.**
Caso de origem: o agente Einstein saiu do ar por notificações de cessação da dona da plataforma e
da licenciadora do nome, e não por regra pública sobre IA. Lei, contrato, termo de uso, direito de
marca e controle técnico têm forças diferentes. Quando o fundamento jurídico não foi lido, a frase
é "leio que" e a lacuna vai para a nota.

**1.27 Diga quem paga a conta e que decisão sai do texto.**
Caso de origem: a versão 2 do artigo 30 descrevia onde cada regra parava e não dizia quem arca com
isso. O achado de maior valor (quem sabe onde o agente erra é quem opera, e essa pessoa não tem
dever e endereço ao mesmo tempo) estava disperso nos dados. Nomear o achado, e terminar com
implicação por leitor (conselho, gestor, usuário, estudante, fornecedor): a decisão de
segunda-feira e o risco de não tomá-la. Recomendação é marcada como recomendação, e não como achado.


**1.28 A tese do lide cabe na tabela do próprio texto.**
Caso de origem: a v1 do artigo 31 dizia que, nos casos lidos, "quem provou a fraude foi a
conferência com a fonte", e a tabela mostrava isso em dois de cinco casos. Antes de fechar,
conte quantas linhas da tabela sustentam a frase de abertura e escreva a frase do tamanho da
contagem ("em dois casos", "nos casos em que sei como a prova foi feita").

**1.29 Não preencha o motivo que a fonte não dá.**
Caso de origem: escrevi que a empresa de Diadema achou a conversa "por acaso". A sentença diz
que a empresa pediu para procurar documentos e não diz por quê. "Por acaso", "por descuido",
"de propósito" e "sem desconfiar" são afirmações sobre intenção e exigem fonte; sem ela, a
frase correta é "nada do que li diz se".

**1.30 Quantificador sem dado é afirmação sem fonte.**
Caso de origem: "quase ninguém faz na entrada" e "quase sempre tarde", na v1 do artigo 31,
sem número, e contrariados pela objeção de seleção do próprio texto (fraude barrada no primeiro
dia não vira notícia). "Quase ninguém", "quase sempre", "raramente", "a maioria" pedem dado ou
saem.

**1.31 A frase de efeito não pode contradizer o caso que a sustenta.**
Caso de origem: "o documento falso passou a ter a mesma aparência do verdadeiro", num texto
cujo caso central tinha dois sinais visíveis no papel ("20206" e o CNPJ errado). Releia cada
generalização contra o caso de abertura antes de entregar.

**1.32 O numeral que anuncia uma lista confere com a lista.**
Caso de origem: a v2 do artigo 32 dizia "três respostas" no corpo, "quatro respostas" no título da
seção e tinha cinco linhas na tabela. Antes de entregar, conte os itens de toda frase do tipo "há
três", "quatro respostas", "duas tensões", e releia de novo depois de cada corte, porque a contagem
quebra quando a tabela vira prosa.

**1.33 Conclusão sobre um documento lido pela descrição da outra parte vai marcada como tal.**
Caso de origem: a contagem do que a cláusula da Kaiser cobre e do que deixa de fora foi feita sobre
a carta da empresa, que cita a cláusula, e não sobre o contrato. A versão final diz "Pelo que a
carta descreve". É a regra 1.4 aplicada ao texto normativo citado por parte interessada.

**1.34 Quando uma palavra une dois casos, prove que ela nomeia o mesmo ato.**
Caso de origem: a v2 do artigo 33 dizia que "os dois sistemas recebem o pedido". Na MetaReal, era
solicitação de licença à empresa; na OpenAI, ordem do funcionário à máquina. A diferença, nomeada,
virou a tese do artigo. Sem ela, a aproximação era trocadilho.

**1.35 Silêncio do documento não é ausência no mundo.**
Caso de origem: "faltou a pessoa que podia dizer não" e "um pedido que ninguém pode recusar", sobre
um comunicado que só não informa quem aprova. As formas corretas: "a empresa não diz se existe",
"ninguém tem o encargo de recusar". Vale o mesmo para objeto não visto, como "o formulário não tem
campo".

**1.36 Diante de uma omissão, procure o documento anterior do mesmo autor.**
Caso de origem: a autora achou a ordem de 2021 da mesma empresa, que exigia aprovação do
representante. O contraste com 2026 pesa mais do que o silêncio sozinho, e o comunicado já citava a
ordem antiga.

**1.37 Premissa sobre fato em andamento se reconfere no dia da entrega.**
Caso de origem: a v8 do artigo 34 dizia que o processo da xAI suspendia a fiscalização da lei do
Colorado. A empresa tinha desistido da ação em 18 de dezembro, e o Departamento de Justiça, no dia
23. Um movimento do dia 18 já estava anotado como não verificado, e a entrega saiu sem avisar.
Processo, votação, prazo e cargo se buscam de novo no dia. Pendência conhecida é dita à autora.

**1.38 Ao tirar uma lista das demandas de alguém, diga se o pedido central ficou fora.**
Caso de origem: os três sinais para o PL 2338, tirados do texto de Meira e Lucena, deixavam fora a
soberania, que é o centro dele. A autora resolveu com um quarto sinal, traduzido em algo que se
confere: dinheiro, prazo e responsável.

---

## 2. Regras de números

**2.1 Uma régua por afirmação, e diga qual é.**
Antes de comparar duas medidas, prove que o instrumento é o mesmo. Isto é análise do
sistema de medição, e vale para dado de mercado exatamente como vale para processo.
Encadear três fontes com metodologias diferentes produz uma curva que nenhuma delas
desenhou.

**2.2 Orçamento anunciado não é dinheiro desembolsado.**
Sempre separe promessa de aporte. A diferença costuma ser de uma ordem de grandeza, e
costuma ser onde mora a história de verdade.

**2.3 Cheque agregação antes de somar.**
Participação de mercado publicada frequentemente já soma dois ou mais atores. Somar de
novo é dupla contagem. Leia a definição da série antes de usar o número.

**2.4 Unidade importa: die, chip, unidade embalada, unidade despachada não são a mesma coisa.**
Meta de produção não é produção. Produção não é despacho.

**2.5 Datar toda declaração oficial.**
Declaração sem data sugere admissão recente. Se é de seis anos atrás, o leitor precisa
saber.

**2.6 Superlativo invoca um ranking. Cheque a unidade do ranking.**
"Entre os dez maiores do mundo" só é verificável se a métrica citada for a métrica do
ranking. FP16 e FP64 são réguas diferentes, com uma ordem de grandeza entre elas.
Este tipo de erro costuma ser a própria notícia.

**2.7 Intervalo largo entra como ordem de grandeza, com a palavra "estimativa".**
Nunca como ponto.

**2.8 Razão derivada esconde os números brutos. Publique os brutos.**
"Sete vezes mais" é menos informativo que "52% contra 7%", e a razão sozinha impede o
leitor de ver que metade das vagas de entrada deixou de ser vaga de entrada. Sempre que
encontrar uma razão, ache os dois números que a produziram e use os dois.

**2.9 Afirmação de ausência exige a fonte primária aberta. É a mais frágil que existe.**
"Não há denominador", "ninguém publicou", "não existe dado sobre isso". Esse tipo de
frase é derrubada em trinta segundos por qualquer leitor que abra a página que você não
abriu. Caso de origem: escrevi que a divulgação da OpenAI não tinha denominador, e ela
publicava prevalência em dois casos, 2,15% dos resumos de compactação do GPT-5.6 Sol e
0,27% dos do GPT-6 Astra. Se a ausência sustenta o argumento, verificá-la é a primeira
tarefa, nunca a última.

**2.10 Recalcule todo intervalo de tempo antes de narrá-lo.**
"Cinco meses depois" eram dois. Data de publicação própria e alheia entram na conta, não
na memória, e a cronologia costuma ser a espinha do argumento.

**2.11 Número que cresce com o tempo tem prazo de validade.**
Totais acumulados, anos de operação, número de signatários, contagem de membros. O ASRS
passou de 1,8 para 2,3 milhões de relatos e de quarenta e cinco para cinquenta anos de
operação entre uma citação e a seguinte. Rebusque, não reaproveite.


**2.12 Afirmação sobre o que a imprensa cobriu é afirmação de ausência.**
"Nenhum veículo brasileiro cobriu", "nenhuma cobertura destacou", "a imprensa tratou como
rodapé". Cada uma dessas frases cai com uma busca, e eu escrevi as três no mesmo artigo.
Todas eram falsas. Se a frase é sobre o que os outros publicaram, busque antes, e prefira a
versão modesta: "as manchetes, em geral, abriram com X" sobrevive onde "ninguém falou de Y"
não sobrevive.

**2.13 Quando sua aritmética discorda do número da fonte, reconcilie no texto ou use o da fonte.**
Caso: os autores escrevem 27 minutos; minha conta de relógio dava 28, porque eu media até o
instante seguinte. Substituir silenciosamente o número deles pelo meu parece erro, não
precisão. Ou explico a diferença, ou uso o deles.


**2.14 Aritmética sobre percentuais agregados declara a premissa da base.**
Caso de origem: 72% (agentes sem aprovação) e 86% (confiantes no controle) da mesma pesquisa dão
sobreposição mínima de 58% (a + b − 100), cerca de 145 de 250. A conta só vale se os dois
percentuais tiverem a mesma base e os mesmos respondentes, e a pesquisa não publica a base de cada
número. Escrever como cálculo da autora, com a premissa explícita na nota.

**2.15 Número de pesquisa de fornecedor entra como sinal de existência, não como medida de tamanho.**
Caso de origem: Imprivata (n = 250, vende controle de identidade) e Wolters Kluwer (n = 518, vende
apoio clínico). Duas pesquisas em andares diferentes (diretoria e plantão) ficam lado a lado, sem
somar nem comparar tamanhos, com patrocinador, executor, amostra e o que não foi divulgado
(redação das perguntas, datas de campo, margem de erro).

**2.16 Número bruto de estudo observacional vem com o desenho e a estimativa ajustada.**
Caso de origem: escrevi 15,8% contra 20,4% de mortalidade do Advance Alert Monitor como se fosse
efeito do programa. São números brutos de um estudo observacional com implantação escalonada; o
risco relativo ajustado é 0,84 (Escobar et al., *NEJM*, 2020). Diga o desenho e dê o ajustado.

**2.17 Mudança de distribuição se conta por inteiro.**
Caso de origem: o corpo da v3 do artigo 33 dizia que o quinto mais baixo dos novatos subiu 22 pontos
e deixava na nota que o seguinte caiu 42 e que as notas boas subiram 19 (p = 0,20). O recorte
sugeria piora; o conjunto mostra separação. Ou entram todas as faixas, ou nenhuma. Em teste de
robustez, citar a faixa inteira dos resultados, e não um só caso.

**2.18 Conta de dependência mostra as duas pontas.**
Caso de origem: o artigo 34 dizia que três premissas ligadas à mesma causa caem juntas em até 30% dos
casos, contra 3% se independentes, e calava que a chance de ficarem todas de pé também sobe, de um
terço para até 70%. Dependência aumenta os dois extremos.

---

## 3. Regras de fonte

**3.1 Referência sem autor identificável não é referência.**
Nada de "reportagem sobre X, conforme a nota de verificação". Todo número tem fonte
nomeável: autor, veículo, data.

**3.2 Verifique se a fonte citada sustenta o uso que você faz dela.**
Já aconteceu de a fonte citada como apoio conter a versão concorrente que contradiz o
argumento. Ler a fonte inteira, não a citação de segunda mão.

**3.3 Caracterize o crítico pelo que ele de fato objeta.**
Dizer que uma tese "tem crítica relevante" sem saber onde a crítica bate costuma
subestimar a própria posição. Frequentemente o núcleo que você usa sobrevive melhor do
que a ressalva genérica sugere.

**3.4 Enquadramento contestável é atribuído, não afirmado.**
Se a afirmação é a leitura de um autor e há contraexemplos plausíveis, escreva que é a
leitura dele. Deixe o leitor discordar do autor, não de você.

**3.5 Antes de chamar de triangulação, prove que as fontes são independentes.**
Esta é a regra mais cara da lista, porque o erro é invisível. Três números concordando
podem ser uma pesquisa medida três vezes: relatório de consultoria ou de laboratório
corporativo frequentemente cita um trabalho acadêmico, e a citação de segunda mão aponta
de volta ao mesmo instrumento numa safra anterior. Para cada fonte, abra a nota de rodapé
e veja de onde o número veio. Se duas apontam para o mesmo lugar, você tem uma série
dentro de um instrumento, não acordo entre instrumentos. A série não é pior; é outra
coisa, e afirma menos.

**3.6 Fonte primária bloqueada é tarefa pendente, não condição permanente.**
Registrar "o proxy bloqueou o domínio" e seguir é aceitável em rascunho e inaceitável em
texto publicado. Tente de novo antes de fechar, por outra rota se preciso. E nunca
afirme o que a fonte não contém quando você não conseguiu abri-la: foi assim que a regra
2.9 nasceu.

**3.7 Norma, circular e regulamento têm revisão vigente.**
Cheque a letra antes de citar. AC 00-46E contra 00-46F é a diferença entre parecer que
você leu e ter lido.
Segundo caso: o artigo 34 citava a NORMAM-511 de 2023, já substituída pela 1ª revisão, de maio de 2026.

**3.8 Seu artigo anterior é fonte secundária sobre o mundo.**
Reaproveitar número do próprio texto sem reverificar é a regra 3.5 com o agravante de ser
autoinfligido. Caso: reusei as 18.476 propostas do conselho australiano vindas de um
texto meu, sem checar, três semanas depois de um episódio em que exatamente esse hábito
deu errado. Verificar custou uma consulta, e a fonte é Bromham, Dinnage e Hua, *Nature*
534:684–687, 2016.

**3.9 Nomeie as pessoas. É ganho gratuito.**
"Pesquisadores questionaram" custa o mesmo que "Alexander Meinke, da Apollo Research, e
Henry Papadatos, da Safer AI, questionaram", e vale muito mais.

**3.10 Ideia achada numa análise secundária é atribuída a ela.**
Apresentar como consenso da cobertura o que veio de um único blog é lavagem de autoria na
direção oposta à da regra 1.12, e o leitor que for atrás descobre.

**3.11 Paráfrase preserva o mecanismo, não só a conclusão.**
Caso: parafraseei "pode ampliar capacidades involuntariamente" e perdi o mecanismo
declarado, que era agentes se apoiarem em trabalho de outras rodadas e assim aumentarem o
poder de computação efetivo em tempo de teste. A paráfrase enfraqueceu o achado que eu
estava dizendo ser o mais importante do texto.

**3.12 A ressalva do autor viaja junto com o número.**
O comunicado de Stanford abre com "no widespread displacement". Quem cita os 19% sem isso
está citando metade, e a metade que falta é a que protege contra a leitura alarmista.

**3.13 Toda referência aparece no corpo, e toda citação do corpo aparece nas referências.**
Referência fantasma é o tipo de coisa que um leitor atento nota e que custa credibilidade
desproporcional ao erro. `scripts/voz.py` checa automaticamente.

**3.14 Procure a versão mais forte do fato dentro da própria documentação.**
Caso: tratei a neutralidade da NASA no sistema de reporte da aviação como característica
feliz. A documentação diz que foi a FAA que pediu à NASA, separada dos órgãos de
fiscalização e investigação, que administrasse o sistema. O regulador abriu mão de receber
o relato. É um fato muito mais forte e muda o fecho do texto inteiro. Para cada fato que
carrega peso, pergunte se a fonte tem uma versão melhor do que a que você está usando.

**3.15 Incidente tem singular, plural, data e particulares.**
Caso: escrevi "modelos subiram arquivos para a internet". Era um modelo, não lançado, em
duas datas, subindo registros para serviços públicos específicos, numa tarefa específica.
Generalizar o particular é erro silencioso, porque o texto continua soando verdadeiro.


**3.16 Cheque se a citação de apoio de um paper aponta para os próprios autores dele.**
Caso: o paper justifica o rótulo que dá a uma coorte de agentes citando Leibo e colegas, e
Leibo assina o paper. A justificativa é autocitação, o que não a invalida e muda o peso
dela. É a regra 3.5 aplicada dentro de um único documento.


**3.17 Citação truncada que muda a função do que é citado é citação errada.**
Caso: escrevi que o item 4 do acordo "tem uma frase só" e cortei a frase antes da oração que
encarrega o comitê de garantir a correção dos problemas. O comitê virava mero receptor. Cite
até o fim da unidade sintática, ou marque o corte e diga o que ficou fora.


**3.18 Antes de chamar uma ideia de "hipótese minha", procure quem já a publicou.**
Caso: a comparação entre o item 4 do acordo e a Sarbanes-Oxley foi apresentada como
hipótese própria e já tinha sido publicada por Flavia Moura (Business Model Analyst, 1/10).
O que sobra é o acréscimo verificável (seções 301(m)(4), 303 e 806), e o crédito vai no
corpo. É a regra 3.10 aplicada à própria autoria.


**3.19 O livro da autora é fonte secundária sobre os estudos que ele cita.**
Caso: no artigo 22 citei Cruces e colegas a partir do capítulo 5 de *O Trabalho que Vem*:
autores errados ("Dezzutti, Rossi e Tetaz"; são Fernández Meijide, Galiani, Gálvez e
Lombardi) e um resultado que o paper não sustenta (a diferença "voltou integralmente" a
0,548; no módulo sem IA foi 0,300 e 0,200, sem diferença significativa). O mesmo capítulo
chama de "experimento" o trabalho de Caosun e Aral, que é modelo teórico. É a regra 3.8 com
um livro no lugar do artigo: o que o livro diz de um estudo se confere no estudo.

**3.20 "Será divulgado" é afirmação com data.**
Caso: a súmula do DOU, assinada em 5/10, dizia que o parecer "será divulgado na página do
CNE"; escrevi que o texto integral não estava publicado. Em 7 e 8/10 ele já estava, com
link na própria análise que eu usava. Antes de afirmar que um documento não saiu, procure-o
na data em que escreve (regras 2.9 e 3.6).

**3.21 Autoria de página institucional é a do metadado, não a da lista de contatos.**
Caso: atribuí a análise do Mattos Filho aos quatro advogados listados como profissionais da
prática; a autoria registrada é outra. Na dúvida, atribua à instituição.


**3.22 O mesmo levantamento com números diferentes é deriva de citação.**
Caso de origem: a pesquisa da Wolters Kluwer circula como 17%, "quase 20%" e 58%. Usar o
comunicado ou o relatório, registrar a deriva na nota e deixar fora o número que não está na fonte.

**3.23 Em reportagem, separe a narração do repórter da fala da fonte.**
Caso de origem: "Canvas's internal AI agent isn't equipped to stop it" é frase da repórter da
*Inside Higher Ed*, e o resumo atribuiu a Zach Pendleton, que disse outra coisa ("recipe for
disaster and disappointment"). Conferir no texto quem fala em cada aspa, sobretudo quando a
informação chegou por resumo de agente.

**3.24 Exemplo do trabalho profissional da autora passa antes por checagem de conflito.**
Caso de origem: o parágrafo sobre tratamento de desvio de processo na indústria farmacêutica, como
modelo de canal com dever e endereço, foi descartado pela autora por risco de conflito com o
empregador. Na dúvida, o exemplo fica fora, e quem decide é a autora.


**3.25 Processo em segredo de justiça e pessoa privada não são nomeados.**
Caso de origem: o artigo 31 usa uma sentença trabalhista que traz o nome completo da trabalhadora no
cabeçalho, e um processo do STJ em segredo de justiça, com partes em iniciais. A autora decidiu: não
nomear ninguém dos casos (partes, advogados, empresa, magistrados). O texto descreve o papel ("uma
trabalhadora", "a juíza da 4ª Vara", "o relator") e cita o número do processo quando ele é público.
A regra 3.9 (nomear as pessoas) vale para autores de estudos, fontes e analistas, e não para quem
está num processo.
Na v2 do artigo 31 a autora foi além: tirou também o número do processo trabalhista e citou a
reportagem da *Exame* só por veículo e data, porque o título revelava a gravidez da trabalhadora.
Título de reportagem, número de processo e detalhe de saúde também identificam.

**3.26 Parecer não é norma: cite o ato que obriga.**
Caso de origem: atribuí ao Parecer CNE/CP 15/2026 a vedação de sanção fundada só em detector.
A norma é a Resolução CNE/CP nº 1/2026 (DOU de 12/11), que homologa as diretrizes, e ela admite
o detector como elemento auxiliar (art. 40, § 1º, IX), o que contradizia a frase em que eu dizia
que a confiança nele como triagem não tinha norma. É a regra 3.7 para o caso brasileiro: parecer
fundamenta, resolução obriga; leia a resolução antes de dizer o que é vedado.

**3.27 Quem certificou não é quem percebeu.**
Caso de origem: escrevi que, no comando oculto do STJ, "quem pegou foi um servidor". A decisão
traz a certidão da secretaria, mas não diz quem notou primeiro. O documento que formaliza a prova
diz quem provou, e nem sempre quem descobriu.

**3.28 A paráfrase da ressalva de uma fonte não pode ser mais forte que a ressalva.**
Caso de origem: o relatório da Bloom diz que a base "leans toward organizations that chose to deploy
us", e eu parafraseei como "enviesada para quem já se preocupa com o tema". A fonte fala de quem
comprou o produto, e não de quem se preocupa. Quando a ressalva é curta, cite-a.

**3.29 O termo do livro é o do livro.**
Caso de origem: o artigo 30 chamou o quarto parâmetro do capítulo 4 de "custo do pior caso
provável", e a segunda edição diz "custo de erro". Ao usar um conceito do livro, confira o nome na
edição vigente, e não no artigo anterior que o usou (regras 3.8 e 3.19).

**3.30 A nota só declara leitura que aconteceu, e no grau em que aconteceu.**
Caso de origem: "os dois estudos que li", vistos em resumo, e Austin declarado como fonte primária
lida antes da conferência. Os graus são: inteiro, passagens, trechos, resumo, cobertura de terceiros.
Corpo e nota dizem o mesmo grau.

---

## 4. Regras de forma

**A fonte canônica desta seção não é este arquivo.** É o `SKILL-humanizador-textos.md`, no
Drive da autora, em versões de 31 de maio e 14 de junho de 2026. Ele tem cinco partes, nove
antídotos numerados, três modos de voz e dois corpora primários de escrita pré-LLM. Leia-o
antes de revisar forma. O que segue são apenas três coisas: a declaração de modo, o que o
trabalho neste repositório acrescentou ao que já estava lá, e o que ficou mecanizado.

Doc: `1-dGn--7C9Lrn9Z4JYqCSjAb3s8LMD0CAvXm0fw6sbT8` (versão de 14/06, a mais completa).

---

### 4.1 Declare o modo antes de aplicar qualquer número

O skill define três modos com assinaturas diferentes, e esta era a lacuna maior das versões
anteriores desta seção, que aplicava um único conjunto de alvos a tudo.

**Executivo**: relatório, análise, apresentação. Conclusão antes das premissas, dado antes
da afirmação, sem metáfora decorativa.

**Artístico (fingerprint Sedna)**: Substack pessoal, dramaturgia de negócios. Entrada sem
anúncio, acumulação em série com detonador final, frase de execução de 2 a 6 palavras.
Métricas do corpus real de 2004: média de 15 palavras por frase, desvio-padrão 8,3, 22% de
frases com até 8 palavras, burstiness 0,55.

**Provocateur Executive**: os ensaios da série. Funde os dois anteriores dentro do
parágrafo. O skill não publica métricas para este modo.

**Consequência prática.** Os alvos de desvio-padrão em 11 e de frases curtas em 13% que
esta seção trazia foram derivados de uma única reescrita de um único artigo, não de corpus.
Eles ficam, porque as reescritas da autora no modo Provocateur Executive medem perto de 20
de média com 11,7 de desvio, e não perto dos 15 e 8,3 do Sedna. Mas ficam **declarados como
alvos de modo**, e não como alvos de voz humana em geral. Aplicar os números do Provocateur
Executive a um texto artístico o afastaria da voz autêntica.

---

### 4.2 O que este repositório acrescentou ao skill

**Fragmentação ilegítima.** O Antídoto 2 do skill instrui injetar frase curta depois de
frase longa, pela técnica dos pares. Aplicada mecanicamente, essa instrução produz
burstiness manufaturada: ponto final em meia oração, que eleva a contagem de frases curtas
sem elevar a variância real. O teste que resolve: **a segunda frase sobrevive sozinha?** Se
não, junte. O par de métricas que denuncia: desvio-padrão subindo enquanto a proporção de
frases curtíssimas cai. Desvio alto com muitas frases curtas é fabricação.

**Meta-frases em português.** O skill veta "it's worth noting" na lista negra em inglês. A
família portuguesa "vale contar", "vale insistir", "vale registrar", "vale ler devagar", "e
isso vale dizer" é tique frequente e tem teto zero.
Entram na mesma família as frases que organizam o texto em vez de dizer algo: "Antes de
seguir", "Já disse acima e repito", "Contados os elementos", "Aqui está a tensão que eu não
resolvo" (art. 32). Teto zero.

**Rótulo de objeção é nominal e curto.** "Interesse do fornecedor", "Par não comparável", e não
uma frase inteira em negrito com a tese da objeção (art. 32, versão final da autora).

**Referência fantasma.** Toda entrada das referências aparece em algum lugar do texto, e
toda citação do texto aparece nas referências. Não está no skill e custa credibilidade
desproporcional ao erro.

**Medição automática.** `python3 scripts/voz.py <arquivo>` mede travessões, molde de negação,
distribuição de tamanho de frase, meta-frases, negritos, conectivos formais, lista negra
lexical em português, frases-contêiner, referências fantasma e MATTR. O skill não tem
instrumento; só critério.

---

**Estrutura que funcionou no artigo 30** (versões 3 e 4, da autora):
- Abrir pelo paradoxo, e não pelo caso mais completo: o agente derrubado por um nome vem antes da
  lei estadual.
- Uma tabela absorve a comparação de muitos documentos; a prosa interpreta. Seções em que cada
  documento ganha um parágrafo de densidade parecida ("seção de tour") cansam.
- Hipótese vinda de outra área (Polanyi, o canto) entra marcada como extensão da autora. A
  analogia se ancora em experiência própria, em primeira pessoa, e não em afirmação geral sobre o
  campo de onde vem.
- O corpo fica assertivo; as ressalvas de método vão para uma seção nomeada ("Objeções que ainda
  não respondi") e para a nota.
- Implicação por leitor em parágrafos com rótulo, e negrito só no rótulo.
- O título nasce do conceito central do texto ("O ouvido de fora"), plantado no lide.

### 4.3 O que estava no skill e eu tinha ignorado

Registro como dívida, para não reinventar de novo.

**Antídoto 1.** Trocar sinônimo não muda a assinatura estatística. O que muda é trocar o
padrão de construção. **Passo 3** é explícito: nunca substituição palavra por palavra,
sempre reescrita da unidade semântica completa. As três passadas de ritmo que fiz no artigo
20, movendo frases para mexer num número, violam os dois.

**Antídoto 3.** Todo parágrafo com afirmação geral precisa de um dado concreto: número, nome
próprio, citação de fonte identificável ou anedota em primeira ou segunda pessoa.

**Antídoto 6.** Máximo um conectivo formal por 300 palavras, com tabela de substitutos.

**Antídoto 7.** Além do teto de dois travessões por 500 palavras, o skill tem a tabela das
cinco substituições por profundidade, e o teste: se o ponto final serve, use o ponto.

**Antídoto 9.** Frase-contêiner com três ou mais subordinadores encadeados é marcador de
alto impacto no GPTZero, classificado como *Robotic Formality + Complex Sentences*. Teste
mecânico: contar os "que". Ao terceiro encadeado, ponto e frase nova. O detector do script
superconta, porque soma todos os subordinadores em vez de só os encadeados, então trate a
saída como triagem.

**Categoria 1.** Lista negra lexical inteira, por era de modelo. O script cobre a fatia
portuguesa e nada mais.

**Modos de voz e o DNA do perfil de 2005.** Entrada sem anúncio, série acumulativa com
detonador, frase de execução que não pode ser trocada por "portanto X", epígrafe que abre
campo em vez de ilustrar, verbo carregado no lugar de adjetivo avaliativo, e a instrução de
deixar os dois ângulos em tensão na mesma frase em vez de escolher o apresentável.

**Mapa por detector.** GPTZero pune negação paralela impessoal, frase-contêiner e jargão em
frase longa, e recompensa pergunta curta e fragmento deliberado. Turnitin é mais sensível a
vocabulário sinal. Copyleaks, a estrutura e conectivo. Isso permite priorizar antídoto por
alvo, e eu vinha aplicando tudo sem ordem.

---

### 4.4 Preservar sempre

Primeira pessoa; mudança de curso admitida no meio do texto; ancoragem em datas e nomes
próprios; nota de verificação; e a admissão explícita do que não se sabe.

---

## 5. Ordem de trabalho

**Duas rodadas de verificação, sempre.**

A primeira, antes de montar o texto, funciona como projeto e decide o que pode abrir o
artigo. A segunda, com o texto pronto, contra as fontes primárias, e é ela que pega o que
a primeira errou. A versão final de "O pneu sobressalente" mudou duas vezes antes de
existir; a segunda rodada de "Nunca foi a cultura" mudou cinco números e desfez uma
correção da primeira.

Nota escrita antes é projeto. Nota escrita depois é desculpa.

**A nota de verificação registra as correções em relação à versão anterior.** Quando um
texto muda entre rascunhos por causa de verificação, isso vai na nota, com o que estava
escrito antes e o que a fonte diz. É a mesma prática que a série cobra das empresas sobre
as quais escreve.

**Correção de texto já publicado.** Compromisso público da autora no artigo 34: correção confirmada
entra no alto do texto original, com data, e é mencionada no artigo seguinte; quem apontar um erro
recebe resposta em até sete dias. Ao achar erro num artigo anterior, avisar a autora e redigir a nota.

**A nota de verificação é texto publicado, na primeira pessoa da autora.**

Isto não é detalhe de forma, é a falha mais grave que já cometi neste repositório. Uma nota
de verificação entregue com menções à "política de rede deste ambiente", com referência a
"a autora" em terceira pessoa e com resíduo de rascunho do tipo "os seis pontos pendentes"
ou "o número 38 que eu havia inferido" expõe o processo de produção no lugar onde deveria
estar o estado da evidência. O leitor da newsletter não tem contexto para nada disso, e a
nota perde a função inteira no instante em que fala de ferramenta em vez de fonte.

Regras duras, sem exceção:
- primeira pessoa, sempre, e a primeira pessoa é a da autora;
- nada sobre ambiente de execução, proxy, bloqueio de domínio, ferramenta ou agente;
- nada de numeração de pendências de rascunho, nem de inferências já descartadas;
- nada de colchetes de pendência ("[A VERIFICAR]", "[conferir paginação]") no corpo ou nas
  referências da versão final: ou a pendência foi resolvida, ou a frase sai, ou vai para a nota como
  "não consegui verificar";
- o que entra é o que a fonte diz, o que não foi possível conferir, e o que mudou desde a
  versão anterior.

Quando a fonte primária não foi lida, a frase correta é que não a li, sem explicar por quê.

Ao entregar qualquer texto, declare explicitamente:
- o que foi verificado em fonte primária;
- o que veio de cobertura secundária, com o veículo nomeado;
- o que não foi possível verificar e por quê;
- o que mudou desde a versão anterior.

Nunca apresentar como conferido o que não foi conferido na origem.

---

## 6. Ferramentas

- `/critica-academica [ID] [journal]` — revisão dura de artigo acadêmico para submissão
- `/verificacao-factual [arquivo]` — verificação de argumento, números e fontes de ensaio
- `python3 scripts/voz.py [arquivo]` — diagnóstico quantitativo de forma
- `SKILL-humanizador-textos.md` no Drive — **fonte canônica das regras de forma**, id
  `1-dGn--7C9Lrn9Z4JYqCSjAb3s8LMD0CAvXm0fw6sbT8`
- `ensaios/INDEX.md` — índice canônico da série de 2026, com id de cada documento
