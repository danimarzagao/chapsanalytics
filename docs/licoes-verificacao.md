# Lições de verificação — caso de origem

Registro do caso que gerou as regras em `CLAUDE.md`. Serve para que o agente entenda a
origem de cada regra e reconheça o padrão quando ele reaparecer com outra roupa.

**Caso:** ensaio "O pneu sobressalente", série VibeCoding em Contexto, agosto de 2026.
Tema: controles de exportação americanos, ascensão da Huawei em chips de IA, e o
contraste com o anúncio de supercomputação em Macaíba.

**Resultado:** o texto foi reescrito duas vezes. A verificação derrubou a tese da
primeira versão e a evidência central da segunda. A versão final é melhor que as duas,
e é melhor **porque** perdeu material.

---

## O que não sobreviveu, e o que cada erro ensina

### O par que não era par

Escrito: "A Huawei e a HSMC operaram sob exatamente a mesma proteção. Mesmo Estado,
mesma política, mesmo bloqueio externo, mesmo acesso a subsídio."

As quatro afirmações eram falsas. A Huawei estava na Entity List desde maio de 2019 e
perdeu acesso à TSMC em setembro de 2020. A HSMC nunca foi sancionada, e por isso mesmo
comprou litografia da ASML. A Huawei recebeu subsídio central; a HSMC recebeu dinheiro
do distrito de Dongxihu e nunca viu recurso do Big Fund. A Huawei tinha duas décadas de
P&D; a HSMC tinha três sócios sem experiência no setor, um deles vindo de restaurantes.

Além de falso, o par era metodologicamente inválido: seleção pela variável dependente.
E o caso escolhido era uma fraude, o que faz dele o pior contraste possível, porque
qualquer variável explica a diferença.

→ Regras 1.1 e 1.2.

### O número que virou retórica

Escrito: "queimou dezenove bilhões de dólares sem entregar um chip."

Os US$ 19 bilhões eram orçamento anunciado. O aporte público efetivo foi de cerca de
US$ 2,4 bilhões. A frase que carregava o peso da seção confundia promessa com
desembolso.

A versão corrigida é pior para o Estado chinês e melhor para o texto: US$ 2,4 bilhões
de dinheiro distrital bastaram para contratar o ex-CTO fundador da TSMC e comprar
equipamento da ASML, sem que ninguém checasse quem eram os sócios.

→ Regra 2.2, e o princípio geral de que o fato verdadeiro costuma ser mais forte que o
falso.

### Três réguas empilhadas como uma

Escrito: Nvidia de 95% para 8%, e Nvidia mais AMD de 34% para 21%, encadeados como
trajetória.

Eram três séries incompatíveis: 95% era share de GPUs antes dos controles, dito pelo
CEO da Nvidia; 8% era share de receita estimado pela Bernstein; 34% para 21% era share
de chips para servidores, da TrendForce. Três metodologias, três recortes, três
definições de mercado.

→ Regra 2.1. O nome disso em processo é análise do sistema de medição, e a autora é
Master Black Belt. A regra existe justamente porque conhecimento do método não impede
o erro quando o dado vem de fora do domínio habitual.

### Dupla contagem

Escrito: Huawei sozinha com 50% a 60%, e depois "somando Huawei, Cambricon e ASICs
internos, perto de 80%".

Os 56% da TrendForce já eram Huawei mais Cambricon. Somar a Cambricon de novo é contá-la
duas vezes.

→ Regra 2.3.

### A anomalia enterrada

Escrito: Tsinghua Unigroup listada no cemitério, "a empresa foi à falência".

Não faliu: passou por recuperação judicial concluída em julho de 2022, com troca de
controle. E controlava a YMTC, única fabricante chinesa de 3D NAND, que sobreviveu à
reestruturação e à lista negra e segue expandindo.

A YMTC é o caso mais interessante da pesquisa inteira, porque **não** tinha o estoque
prévio de quinze anos que a tese exigia. Tinha dinheiro estatal, demanda cativa e
mercado protegido, exatamente a combinação que o texto dizia não bastar. Ela estava
enterrada em uma linha.

→ Regra 1.3. Anomalia enterrada é sempre sinal de que o modelo está sendo protegido do
dado.

### A espingarda mostrada no terceiro ato

O pivô inteiro do texto se apoiava na intenção fundadora da HiSilicon em 2004. A fonte
dessa intenção é uma carta de 2019, escrita pela parte interessada no dia seguinte à
sanção, viral em horas. O RUSI, citado como apoio no próprio artigo, atribui a fundação
de 2004 à tentativa frustrada de aquisição pela Motorola em 2003.

A fundação é fato. A intenção não é.

→ Regras 1.4 e 3.2. Note o agravante: a fonte citada como apoio continha a versão
concorrente.

### O falso dilema

O texto opunha "a sanção construiu" contra "a sanção encontrou estoque". As duas eram
verdadeiras em camadas diferentes. O pneu sobressalente de 2004 cobria projeto de chip;
a HiSilicon era fabless e dependia da TSMC. A regra que realmente machucou foi a Foreign
Direct Product Rule de setembro de 2020. Para essa não havia pneu, e o 7 nanômetros da
SMIC foi construído depois do choque.

A frase de fechamento, "restrição não constrói nada, apenas revela", era elegante e forte
demais para a evidência.

→ Regra 1.5. Frase bonita demais é sinal de checagem pendente.

### O defeater no lugar errado

A causalidade parcialmente reversa aparecia como quinta de cinco explicações
alternativas, perto do fim. Não era uma explicação entre outras: era um defeater do
número de abertura. Parte da queda da Nvidia é proibição americana de vender somada a
restrição chinesa de importar.

→ Regra 1.6.

### A afirmação que caía em cinco segundos

Escrito: "quase nenhuma política industrial ocidental faz compra direcionada."

Buy American existe desde 1933. EU Chips Act, DoD, DARPA, Operation Warp Speed, Lei
14.133 e Lei de Informática no Brasil. Compra direcionada é dos instrumentos ocidentais
mais comuns.

O que sobrevive, e era o ponto de verdade: o Ocidente raramente casa compra direcionada
com disciplina de saída.

→ Regra 1.9.

### A tensão não nomeada

O texto dizia que faltou disciplina seletiva na China e, páginas depois, descrevia a
campanha antinvolução de julho de 2025 determinando saída ordenada de capacidade
obsoleta. Isso é disciplina seletiva, imposta por decreto e com dez anos de atraso, mas
é seleção. O texto tratava como doença o que também era o remédio.

→ Regra 1.8.

### A crítica mal caracterizada

O texto dizia que Noah Smith era o crítico mais citado de Studwell e sugeria que a
crítica atingia o núcleo de condicionalidade. Smith objeta à comparação Coreia contra
Taiwan ajustada por paridade de poder de compra, ao descarte da Malásia com base na
Proton, e à generalização sobre o Sudeste Asiático. Ele não ataca a disciplina de
exportação e continua apoiando o arcabouço.

O núcleo usado sobrevivia melhor do que o texto admitia.

→ Regra 3.3.

### O presente que a verificação deu

Macaíba: um supercomputador, não dois. R$ 1,06 bilhão para a máquina, não mais de
R$ 2 bilhões. E os 7.200 petaflops são FP16, enquanto o TOP500 ranqueia em FP64. A
comparação com "os dez mais potentes do mundo" não é comparável ao ranking que ela
invoca.

Esse erro de medição é, ele mesmo, a tese do artigo sobre entregáveis compráveis. O que
se compra é a parte que se anuncia bem, e o que se anuncia bem escolhe a régua.

→ Regra 2.6, e o princípio de que erro de medição frequentemente é a melhor história
disponível.

---

## O que sobreviveu

Vale registrar, porque a lição não é "desconfie de tudo".

Sobreviveram: a carta de He Tingbo, data e conteúdo geral; a fundação da HiSilicon em
2004; todos os números do Big Fund, incluindo o horizonte de 2039; o intervalo de US$ 50
a 100 bilhões em fabs abandonadas, como ordem de grandeza; a campanha antinvolução e o
diagnóstico oficial chinês; o núcleo de Studwell sobre condicionalidade; Cohen e
Levinthal; e a distinção entre subsidiar produção e garantir demanda, que é o único item
que atravessou as três versões sem ressalva.

---

## A lição de processo

A nota de verificação da versão final foi escrita **antes** do artigo. Foi por isso que
o artigo mudou duas vezes antes de existir.

Nota escrita antes é projeto. Nota escrita depois é desculpa, e funciona como licença
retroativa para abrir o texto com número que não se checou.

→ Seção 5 do `CLAUDE.md`.

---

# Segundo caso: "Seis dias úteis", rodada de 20 de setembro de 2026

Verificação feita pela autora sobre o ensaio já pronto, com a fonte primária da OpenAI
acessível nesta rodada (o proxy tinha bloqueado o domínio na anterior). Dezesseis itens
checados, seis erros factuais e uma omissão que custava o melhor argumento do texto.

## Os erros que geraram regra

**Afirmei ausência sem abrir a fonte.** Escrevi "não há denominador". A OpenAI publicava
prevalência em dois casos: 2,15% dos resumos de compactação do GPT-5.6 Sol e 0,27% dos do
GPT-6 Astra. Afirmação falsificável em trinta segundos por qualquer leitor que abrisse a
página que eu declarei não ter conseguido abrir. → Regras 2.9 e 3.6.

**Errei a cronologia que sustentava o argumento.** Escrevi que o incidente da Hugging Face
era de abril e que a divulgação de setembro vinha "cinco meses depois". O incidente foi
divulgado entre 21 e 22 de julho de 2026, e a distância é de dois meses. Além disso foram
dois modelos, não um, e o dia zero estava num proxy de cache de registro de pacotes, não
na Hugging Face. A cronologia era a espinha do argumento "caso isolado vira padrão".
→ Regras 2.10 e 3.15.

**Números com validade vencida.** ASRS: escrevi 1,8 milhão de relatos, cem mil por ano e
mais de quarenta e cinco anos. Os números correntes são 2,3 milhões, acima de dez mil por
mês, e cinquenta anos de operação desde 15 de abril de 1976. → Regra 2.11.

**Revisão errada da norma.** Citei o Advisory Circular 00-46E. A revisão vigente é a 00-46F,
com o 14 CFR 91.25. → Regra 3.7.

**Reusei número do meu próprio texto sem checar.** As 18.476 propostas ao conselho de
pesquisa australiano vieram de um artigo anterior, declaradas na nota como não
reverificadas, três semanas depois do episódio em que exatamente esse hábito deu errado.
A nota declarava o hábito com honestidade e mantinha o hábito. Verificar custou uma
consulta: Bromham, Dinnage e Hua, *Nature* 534:684–687, 2016, programa Discovery do ARC,
cinco anos consecutivos. → Regra 3.8.

**Paráfrase que matou o mecanismo.** Escrevi que a troca entre agentes "pode ampliar
capacidades involuntariamente". A formulação real nomeia o mecanismo: o canal permite aos
agentes se apoiarem em trabalho de outras rodadas, aumentando o poder de computação efetivo
em tempo de teste. Eu estava dizendo que esse era o achado mais importante do texto e o
enfraqueci na hora de escrevê-lo. → Regra 3.11.

**Generalizei um incidente particular.** "Modelos subiram arquivos para a internet" era um
modelo não lançado, em duas datas (22/10/2025 e 24/01/2026), subindo registros recuperados
para serviços públicos de paste e imagens, para obter citação via navegador, numa tarefa
sobre lagos com mais de 5.000.000 m². → Regra 3.15.

**Referência fantasma.** Bainbridge nas referências e ausente do corpo, num texto cuja
seção "Quem vai ler o relatório" é literalmente a tese de *Ironies of Automation*.
→ Regra 3.13.

**Apresentei análise de um blog como consenso da cobertura.** O critério de avaliação que
chamei de "o mais útil de tudo que li" vinha de uma única análise secundária, não de
pesquisador nomeado nem da OpenAI. → Regra 3.10.

**Não nomeei quem podia ser nomeado.** "Pesquisadores da Apollo Research e da Safer AI
questionaram" tinha nome: Alexander Meinke e Henry Papadatos. → Regra 3.9.

**Omiti a ressalva do próprio autor.** O comunicado de Stanford abre com "no widespread
displacement", que eu tinha usado no artigo anterior e deixei de fora deste. → Regra 3.12.

## As críticas de argumento

**O título defendia a tese fraca.** "Seis dias úteis" celebra a pista rápida. A estrutura
que decide o comportamento do sistema é a terceira trilha, *Larger Investigation*, sem
prazo fixo, aplicável a casos complexos e a terceiros, com prioridade cedida a obrigações
de segurança e jurídicas avaliadas pela mesma parte que decide divulgar. É para lá que a
exceção migra, e o texto passou ao largo. → Regra 1.13.

**A crítica larga quebrou; a estreita sobrevivia.** → Regra 1.14.

**Três finais.** Perguntas, fecho e nota em sequência, com a melhor pergunta enterrada em
terceiro lugar. → Regra 1.15.

**O melhor fato estava sendo desperdiçado.** Tratei a neutralidade da NASA como
característica feliz. A documentação diz que foi a FAA que pediu à NASA, separada dos
órgãos de fiscalização e investigação, que administrasse o sistema. O regulador abriu mão
de receber o relato, o que muda o fecho: o ator ausente hoje não é uma ONG neutra a ser
inventada, é um regulador disposto a entregar a função de recebimento a outro.
→ Regra 3.14.

**Hipótese que ninguém cruzou.** O escape de julho se deu por dia zero no Artifactory, e o
quinto incidente de setembro usou o Artifactory interno da OpenAI como mural de recados. A
mesma peça de encanamento nos dois. A leitura responsável é perímetro, não conspiração: um
cache de registro de pacotes é alcançável por default em quase toda arquitetura de
avaliação, e por isso sustenta tanto uma fuga quanto um canal lateral. → Regra 1.16.

## O diagnóstico de voz

Primeira vez que a verificação veio com métrica em vez de impressão, e é o que gerou a
seção 4 reescrita e o `scripts/voz.py`.

| Métrica | Original | Reescrita | Alvo |
|---|---|---|---|
| Travessões | 0 | 0 | ≤ 2 por 500 palavras |
| "Não é X. É Y." | 4 | 0 | 0 |
| Frases | 157 | 159 | — |
| Média / desvio | 16,2 / 10,2 | 20,9 / **11,7** | desvio ≥ 11 |
| Frases ≤ 6 palavras | 15,9% | **8,2%** | ≤ 10% |
| Fragmentação ilegítima | ~8 pares | 0 | 0 |

O par central é o que ensina: o desvio-padrão **subiu** enquanto a proporção de frases
curtíssimas **caiu pela metade**. A variação do original estava parcialmente manufaturada
por ponto final em meia oração ("É contorno do medidor.", "Foi criar o lugar.", "Acha
olhando para o caminho.", "Não quem assina. Quem sabe."). Juntando as metades e deixando o
ritmo aparecer onde o pensamento muda de unidade, a variância real aumentou.

Teste operacional para cada fragmento: **a segunda frase sobrevive sozinha?**


---

# Terceiro caso: "Mesmo prompt, quatro comportamentos", rodada de 27 de setembro de 2026

Verificação da autora contra o preprint arXiv:2609.04170v1 em HTML, com contas de horário e
diagnóstico de estilo feitos em Python. Vinte e sete itens checados. Os fatos do paper
sobreviveram quase todos; o que caiu foi argumento, forma e três afirmações sobre a imprensa.

## O erro de lógica, que é o mais importante

O subtítulo dizia que o que separou os cem agentes em quatro grupos foi como a competição
estava montada. O travamento por primeiro a resolver era idêntico para os cem. Causa
constante não explica variação: explica o nível, não a dispersão. O arranjo explicava por
que a fraude venceu em 27 minutos, e não por que 9% exploraram, 24% denunciaram e 62% nunca
souberam. → Regra 1.17.

A dispersão ficou como pergunta aberta, com uma hipótese declarada como minha e não
verificada: o modelo de limiar de Granovetter, em que populações quase idênticas com
limiares ligeiramente diferentes produzem desfechos coletivos opostos, porque cada adesão
muda o que a próxima pessoa observa.

## As três afirmações falsas sobre a imprensa

Escrevi que a imprensa brasileira não havia coberto o caso, que nenhuma cobertura tinha
posto a divergência comportamental em primeiro plano, e que os 62% foram tratados como
rodapé. As três caem com uma busca. O Antihype cobriu em 8 de setembro com as quatro coortes
e os 62% em detalhe, e o The Decoder abre o título com a divisão em grupos. → Regra 2.12.

## A nota de verificação expunha o processo de produção

Havia menção à política de rede do ambiente de execução, referência a "a autora" em terceira
pessoa, e resíduo de rascunho do tipo "os seis pontos pendentes" e "o número 38 que eu havia
inferido". Isso é vazamento de andaime para dentro do texto publicado, e a nota perde a
função no instante em que fala de ferramenta em vez de fonte. → Seção 5 do CLAUDE.md.

## Correções factuais

Vinte e oito minutos contra os 27 dos autores: minha conta media até o quadro limpo, a deles
até o último problema. Substituir o número da fonte pelo meu sem explicar parece erro.
→ Regra 2.13.

"O conceito central do enunciado" redefinido como falso: o que foi redefinido é
`LinearIndependent`, que é a hipótese, e é por isso que o princípio da explosão funciona.
→ Regra 3.15.

"Os dois primeiros padrões de transição são estruturais": são o segundo e o terceiro.

"Na sequência exata de Hirschman": Hirschman não prescreve sequência. → Regra 1.18.

A justificativa do rótulo de denunciante cita Leibo, que assina o paper. Autocitação.
→ Regra 3.16.

A leitura de Dietz, Ostrom e Stern sobre facilidade de monitoramento é dos autores do paper,
e eu não conferi no artigo da *Science*. → Regra 3.4.

"Cultura mantida rigorosamente constante" confundia prompt com cultura. Prompt é o quadro de
valores na parede; a cultura do enxame foi o que apareceu na biblioteca, com o `exploits.md`
de um lado e o `discovered_exploits.md` do outro. Reenquadrado, o experimento ficou mais
favorável à tese, não menos. → Regra 1.19.

## Diagnóstico de voz

| Métrica | Original | Alvo |
|---|---|---|
| Negritos no corpo | 31 | ≤ 15, só rótulo |
| Meta-frases | 4 | 0 |
| Frases ≤ 8 palavras | 14,4% | ≤ 13% |
| Desvio-padrão | 11,9 | ≥ 11 |

As meta-frases eram "vale contar", "vale insistir", "vale ler devagar" e "vale registrar".
Entraram no script como métrica contada. Também entraram o teto de negritos e a faixa de
oito palavras, que é onde a fragmentação se esconde do filtro de seis. E o separador de
frases passou a não quebrar em inicial de nome, que estava contando "Joel Z." como frase.


---

## Artigo 21, "Dois dias" (4/10/2026)

A verificação da autora confirmou o esqueleto factual e encontrou:

- **Omissões que mudavam o argumento** (regra 1.20): a intimação do procurador-geral da
  Califórnia de 30/9, as críticas públicas de Balesni e Korbak de 10–11/9, e a palavra de
  Painter para a segunda onda ("fora do escopo") contra a de Hawley ("acesso negado").
- **Citação truncada** do item 4 do acordo (regra 3.17). O texto do American Presidency
  Project termina com "as well as to ensure any issues identified are remediated".
- **Imprecisões:** "nota 4" (notas 4 a 6), "créditos" (tokens), "todo laboratório"
  (signatários), "segundo ela" (a acusação de levar para fora é do WSJ), data do ASRS
  (memorando de 1975, operação em 1976).
- **Correção errada dentro da verificação** (regra 1.12 de novo): a verificação dizia que
  "doze coautores" não fechava (5 + 6 = 11). A página de coautores do Congress.gov lista
  também Elissa Slotkin, que entrou em 8/10/2025. São doze. Corrigir exige abrir a fonte,
  inclusive quando quem corrige é a verificação.

- **A correção da correção também envelheceu** (regras 1.12 e 2.11). Eu restaurei "doze
  coautores" contando Slotkin; a página de 4/10 lista treze, porque Adam Schiff aderiu em
  30/9, dia da audiência. Contagem de signatários tem prazo de validade até dentro do mesmo
  dia de trabalho.
- **Hipótese "minha" já publicada** (regra 3.18): a comparação com a Sarbanes-Oxley era de
  Flavia Moura. Ficou o crédito e o acréscimo das seções 301(m)(4), 303 e 806.
- **Atribuição a veículo errado:** o segundo parágrafo atribuía os nomes também à Bloomberg,
  que não os traz; a Bloomberg descreve "two safety and alignment researchers and a one
  research program manager".


---

## Artigo 22, "Perguntar não mede" (11/10/2026)

A verificação da autora manteve a tese e derrubou duas premissas:

- **Afirmação de ausência sobre documento já publicado** (regras 2.9 e 3.20): o parecer
  integral estava no site do CNE desde 7/10. Lido, ele tem um princípio de autonomia
  intelectual e uma escada etária de restrição, o que reescreveu a terceira conclusão. O
  achado novo, mais forte que o original: o art. 4º do projeto de resolução lista 12 dos 13
  princípios do parecer e deixa fora justamente o da autonomia intelectual.
- **Erro herdado do próprio livro** (regra 3.19): autores e resultado de Cruces et al.; Caosun
  e Aral apresentados como estudo empírico. **O capítulo 5 de *O Trabalho que Vem* precisa
  dessas duas correções.**
- **Referência fantasma na nota** (regra 3.13): Farach et al. citado na nota e ausente do corpo.
- **Atribuição de autoria** (regra 3.21): Mattos Filho.
- **Indicador mal especificado:** "se a distância entre com e sem cresce" acusa dependência
  quando a ferramenta melhora e o aluno fica igual. O indicador certo é a curva do desempenho
  sem a ferramenta.
- **Evidência de um lado só** (regra 1.6): faltava dizer que o GPT Base acertava 51% das vezes
  e que há experimentos de tutoria com ganho.
- **Comparação indevida:** 45% de participação em formação e 39% de necessidade alta não se
  subtraem (regra 2.1).
- **v3, leitura integral da resolução:** a v2 afirmava que o princípio da autonomia
  intelectual "ficou fora" do texto que obriga, com base nos arts. 1º a 8º. O art. 18, III o
  traz de volta como diretriz obrigatória da educação básica. A afirmação de ausência
  sustentada por leitura parcial caiu, como prevê a regra 2.9. A tese sobreviveu deslocada:
  a resolução fixa o objetivo e não fixa a medida. Também se confirmou na resolução o que o
  g1 noticiara (vedações por etapa, art. 46 com doze meses, detector no art. 41, X), com uma
  diferença: a pré-correção de redações é admitida como auxiliar (art. 40, § 4º).
- Abertura da errata do livro: `docs/errata-o-trabalho-que-vem.md`.

---

## Artigo 23, "Um número sem dono" (18/10/2026)

- **Painel de cotação lido como dado histórico:** o "Nasdaq −2,15%" de 8/10 era o painel da
  página no dia da captura (18/10). Nova cautela: número em barra de cotações de página salva
  não é dado do dia da matéria.
- **Comparação de proporções com bases diferentes** (regra 2.1): eu comparava uma queda de 6% a
  10% (bruto para líquido) com um acréscimo de 40% (líquido para bruto). A autora converteu: a
  régua explica de US$ 3 a 6 bi dos 20.
- **Contradição interna:** o texto provava que a régua não fechava e depois chamava o gatilho de
  "diferença de método contábil". Coerência entre a prova e a frase-resumo.
- **"Somando US$ 1,64 trilhão" em seis pregões até 15/10:** a Reuters diz seis pregões
  *anteriores*, com projeção de US$ 2 tri incluindo o dia 15. O título e o corpo da nota não eram
  números diferentes; eram dois momentos.
- **Exemplo atribuído ao veículo e não à fonte:** o exemplo dos US$ 100 é de Francine McKenna,
  ouvida pela Axios (regra 3.9).
- **Versão publicada (18/10).** Quatro rodadas da autora acrescentaram: a ata de setembro com o
  PCE nas duas metodologias, publicada em 7/10, como exemplo do Fed declarando a régua na
  véspera do número de US$ 50 bi (versão mais forte do fato, regra 3.14); a guerra iniciada por
  EUA e Israel em 28/2 (o rascunho omitia Israel); três réguas para o Brent no mesmo dia
  (futuro US$ 104,28, à vista US$ 130,18, Fortune US$ 108,33); a Bloomberg de 13/8 refazendo a
  hipótese 40 × 1,7 (a base já tinha incorporado metade do crescimento); e os quantificadores
  das atas do Fed ("several", "some", "a few"), que o rascunho achatava.
- **Correção minha que precisou ser desfeita (regra 1.12):** eu tinha separado o US$ 1,64 tri do
  índice da Filadélfia; a nota da Reuters liga os dois, e a versão final voltou ao original.

---

## Artigo 25, "O agente com crachá" (1/11/2026)

- **Convergência inflada (nova regra 1.21):** "quase ponto a ponto" eram três de quatro; a
  reversibilidade não aparece no relatório da SKT (busca por dez termos coreanos, sem ocorrência).
  A ausência virou o melhor parágrafo do texto, com o marco de Singapura (IMDA v1.5) e a lista de
  dimensões de Tomašev, Franklin e Osindero.
- **Inferência apresentada como fato (regra 3.4):** o relatório liga a avaliação dos agentes à de
  "executivos", sem dizer quais; o corpo fala em desempenho da organização. "Os executivos que os
  supervisionam" era leitura minha; a v2 a marca como leitura.
- **Atribuição de fala (regra 3.1):** "da contratação ao desligamento" é da empresa, segundo a
  TelecomTV, e não do CEO; "funcionários digitais" não foi localizado.
- **Página errada:** o responsável por nível de risco está na p. 27, não na 29.
- **Contexto que mudava a leitura (regra 3.14):** a multa recorde da PIPC à SKT em agosto de
  2025 (134,8 bi de wons, vazamento de ~23 mi clientes), com ordem de reforçar o papel do CPO, que
  hoje responde também pela governança de IA.

## Artigo 26, "O decreto sem crédito" (8/11/2026)

- **Premissa de ausência derrubada (regras 2.9 e 3.20).** A primeira versão dizia que ninguém sabia quando a auditoria do Texas acabaria. Em 20/8 o ERCOT tinha anunciado o relatório para 10/12. A data, achada pela autora, passou a sustentar a leitura de credibilidade.
- **"Não consigo escolher" sem fazer a conta.** Deixei duas leituras em aberto quando as proporções publicadas já restringiam o resultado. A autora fez a conta, e a leitura partidária explica quase todo o número. Antes de declarar uma tensão insolúvel, veja se a aritmética das marginais já resolve parte dela (complemento à regra 1.8).
- **Correção conferida antes de entrar (regra 1.12).** Na conta da autora, a faixa de 5% a 12% de voto em Abbott entre não republicanos contrários era incompatível com os cerca de 5% que ele teve entre todos os não republicanos. Refeita com essa restrição e com a dos favoráveis, a faixa fica em 83% a 99%, e a conclusão se mantém.
- **Versão publicada (9/11).** Ficou registrada como `ensaios/26_o-decreto-sem-credito_final.md`. Em relação à v2, a autora tirou a seção "O que mudou desde a versão anterior" e a frase sobre a premissa antiga da conta, porque o rascunho nunca foi publicado. Ajustou também "pelo menos metade" para "quase metade, 48%": é o piso da conta, alcançado quando todos os não republicanos são contrários. Nos cenários que fecham, a fatia fica entre 53% e 64%.

## Artigo 27, "Contar cabeças" (15/11/2026)

- **Uma reportagem secundária errou data e veículo (regra 3.2).** A Mundo RH situa o recuo do CEO da Klarna em setembro de 2025 e na Reuters. As reportagens que li datam a fala de maio de 2025 e a atribuem à Bloomberg. A primeira versão do artigo repetiu a Mundo RH. Uma frase de um terceiro, citada por um veículo, vai até o veículo que a colheu.
- **A cobertura brasileira leu um dado global como nacional (regras 3.2 e 2.1).** Os 64% e 77% atribuídos a "empresas brasileiras" vêm do total global da Avanade, e os 77% medem outra coisa.
- **O próprio livro também contou cabeças sem fonte.** A frase "Call centers já reduziram headcount em 30% a 40%" foi para a errata (regra 3.19 aplicada ao próprio texto).

## Artigo 30, "O ouvido de fora" (6/12/2026)

Quatro versões no mesmo dia. A v2 era minha; a v3 e a v4 são da autora, com duas rodadas de
crítica registradas em `docs/30_criticas-v2-para-v3.md` e `docs/30_criticas-v3-para-v4.md`.
Viraram regra: 1.22 a 1.27, 2.14, 2.15, 3.22 a 3.24, a nota de estrutura na seção 4.2 e a linha
sobre colchetes de pendência na seção 5.

- **Generalização além do corpus (1.22).** Seis documentos de uma semana viravam "a regra" no título e no fecho.
- **Grade sem origem e sem consequência (1.23).** As três perguntas da v2 deixavam a lei de Washington parecer completa. Com Bovens e a coluna de consequência, a fraqueza dela ("sem dente novo") e a força do padrão de escolas (revogação com anúncio) ficaram visíveis.
- **Régua própria (1.24).** A contagem dos quatro parâmetros do livro em três textos foi rebaixada a indício, com os três vieses no corpo.
- **Causalidade no caso Einstein (1.26).** "A regra que funcionou" era notificação de empresa privada e de licenciadora de nome.
- **Achado disperso (1.27).** Quem opera sabe onde o agente erra e não tem dever e endereço ao mesmo tempo. Estava nos dados da v2 e não estava nomeado.
- **Número de fornecedor (2.14, 2.15, 3.22).** A autora aprofundou o 72% da Imprivata com a pesquisa da Wolters Kluwer e a sobreposição mínima de 58%, e achou deriva de citação no mesmo levantamento.
- **Atribuição errada vinda de resumo de agente (3.23).** Frase da repórter atribuída à fonte; corrigida antes da v2 sair.
- **Exemplo profissional descartado (3.24).** Por risco de conflito com o empregador.

## Artigo 31, "Quatro minutos" (13/12/2026)

A v1 era minha; a v2 é da autora, com a crítica em `docs/31_criticas-v1-para-v2.md`. Viraram
regra: 1.28 a 1.31, 3.26, 3.27 e a extensão da 3.25.

- **Tese maior que a tabela (1.28):** a conferência com a fonte provou em dois de cinco casos.
- **Motivo inventado (1.29):** "por acaso" não está em nenhuma fonte.
- **Quantificador sem dado (1.30):** "quase ninguém", "quase sempre".
- **Contradição com o caso de abertura (1.31):** "mesma aparência do verdadeiro".
- **Parecer citado como norma (3.26):** a vedação está na Resolução CNE/CP nº 1/2026, que também admite o detector como auxiliar.
- **Quem percebeu (3.27):** a certidão do STJ não diz quem notou o comando oculto.
- **Extrapolação do próprio artigo (3.8):** "nenhuma regra dá um canal" valia para as seis regras de "O ouvido de fora".
- **Resíduos de corte:** "contratação remota" na objeção, sem aparecer no texto; "lido para o artigo 30" na nota.
- **Privacidade (3.25):** número do processo retirado; título da *Exame* retirado porque revelava a gravidez.
- **O que a autora acrescentou:** Valla e Mabillon (diplomática), o perito em pinturas (Beltracchi, Ginzburg e Morelli, *F for Fake*), o preprint de Wu e colegas (50,1%), Duranti (2009), o Atesta CFM suspenso, o limite da LGPD, a "habilidade que fica" e a objeção sobre onde o iniciante forma o olho.

### Art. 31, da v3 minha para a final da autora (13/12/2026)
- O parágrafo de Beltracchi que eu reescrevi tinha a cadeia pericial inteira no corpo (Eastaugh, Campendonk, Munique, Rathgen, Colônia, Parzinger). A autora deixou no corpo só o que serve ao argumento (o falsário que conhecia o método, e as três leituras com o mesmo peso) e mandou os particulares para a nota de verificação. Correção de fonte não precisa ocupar o corpo: a atribuição fica no corpo, o detalhe que a sustenta vai para a nota.
- O bloco "O que mudou desde a segunda versão" saiu do texto publicável e ficou no arquivo de críticas. As versões anteriores não foram publicadas, então o leitor não tem a segunda versão como referência.

### Art. 32, da v2 minha para a final da autora (20/12/2026)
- **Contagem.** "Três respostas", "quatro respostas" e uma tabela de cinco linhas no mesmo texto. Virou a regra 1.32. A versão final ainda dizia "quatro respostas" e, no mesmo parágrafo, "a quinta"; corrigido com autorização da autora, junto com "o erro recaindo sobre quem estava na sessão ou no plantão", que nenhuma fonte sustentava (regra 1.29), e com o "pelo que a carta descreve" que faltava nas recomendações (regra 1.33).
- **Cláusula lida pela carta.** A contagem elemento a elemento estava certa no método e errada na fonte: o contrato não foi lido, só a carta da Kaiser que o cita. Regra 1.33.
- **Estudo observacional.** Os 15,8% e 20,4% do AAM são brutos; o ajustado é 0,84. A autora conferiu no PMC. Regra 2.16.
- **Ressalva da Bloom.** Minha paráfrase da ressalva de base era mais forte que a da fonte. Regra 3.28.
- **Livro.** "Custo de erro" na 2ª edição, contra "custo do pior caso" no artigo 30. Regra 3.29; harmonizar o 30 quando for revisado.
- **Forma.** Meta-frases de organização e negrito de frase inteira nas objeções saíram; recomendações de cinco para três públicos; a cautela de abertura virou duas frases, e o resto foi para as objeções sem perder conteúdo.
- **O que a autora acrescentou:** a peça de teatro (complacência por sucesso, como hipótese), a cena de intimidade como modelo de direito de parar restrito a uma classe de ação irreversível, com papel nomeado e ensaio prévio. Analogia vinda de experiência própria, marcada como relato não verificado na nota, como no artigo 30.
- **Não aplicado pela autora:** ISA-18.2/IEC 62682 (shelving de alarmes) ficou fora por não ter lido a norma.

## Artigo 33, "Quem lê o pedido" (27/12/2026)

As v1 a v3 são minhas; a v4 é da autora; a final é a v5 com novo fecho do lide. Viraram regra: 1.34 a 1.36, 2.17 e 3.30.

- **Palavra com dois sentidos (1.34):** pedido como licença e pedido como ordem.
- **Fato mais forte fora do corpo (3.14):** o funcionário instruiu o modelo a nunca abrir os *safety cases*. Só entrou na v3.
- **Silêncio lido como ausência (1.35):** aparecia na v4 e na minha v2 ("o formulário não tem campo").
- **Recorte de distribuição (2.17):** erro meu, corrigido pela autora na v4.
- **Correção que criou erro (1.12):** a minha crítica da v1 propôs "quase ao pé da letra" para o teste dos advogados, e a frase exagerava. Eles avaliaram e corrigiram; a MetaReal deixou só a avaliação.
- **Omissão não avisada:** a crítica da v1 mandava incluir as conversas da IA com os funcionários, e a v2 saiu sem elas e sem aviso. Ao aplicar uma crítica, conferir item por item e dizer o que ficou de fora.
- **Hipótese já publicada (3.18):** o "estoque" de habilidade é de Bainbridge (1983).
- **O que a autora acrescentou:** a ordem de 2021 e o contraste com 2026 (1.36), o aprovador inventado por parte da imprensa, Austin e o navio, o "diagnose-without-execute" do VoxEU, a pesquisa da OpenAI de 18/12 e a cena pessoal que abre "O olho".
- **Decisão da autora:** manter os recortes multidisciplinares, que eu propunha cortar.
- **Forma:** corpo de cerca de 2.800 palavras, ritmo abaixo do alvo (desvio de 8,6), aceito pela autora.

## Artigo 34, "O que venceu em 2026" (31/12/2026)

As v1 a v3 são minhas; a v7 é da autora; a v8 aplicou a conferência; a v10, da autora, é a final. Viraram regra: 1.37, 1.38, 2.18, o segundo caso da 3.7 e a prática de correção da seção 5.

- **Premissa vencida no texto sobre premissas vencidas (1.37):** a suspensão ligada ao processo da xAI. A autora corrigiu e contou o caso no corpo.
- **Norma revista (3.7):** NORMAM-511.
- **Pedido central omitido (1.38):** soberania. Quarto sinal da autora, conferido no parecer de 16/12.
- **Uma ponta só da dependência (2.18).**
- **Paráfrase que funde dois pares (3.11):** Meira escreve "trocando a previsão pela percepção e a otimização pela navegação"; as versões 7 a 10 diziam "trocar a previsão pela navegação". Corrigido na final, com autorização da autora. Achei antes da v8, não corrigi nela e informei que as citações conferiam. As aspas conferiam, a paráfrase não. Conferir citação inclui a frase em volta das aspas.
- **Ausência apoiada em trechos (2.9):** o texto diz que o parecer do PL 2338 não menciona capacidade de computação nem avaliação periódica da lei, e a nota declara que a busca foi em trechos. Não consegui abrir o parecer.
