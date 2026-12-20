# Quem pode desligar: relatório de melhorias (v2 para versão final)

Artigo original: `quem-pode-desligar_v2.md` (Substack, 20 dez. 2026). Versão final: `claude/quem-pode-desligar-final.md`.

## 1. Resultado em números

| Medida | v2 (original) | Versão final |
| --- | --- | --- |
| Palavras do corpo | 3.430 | 3.154 (−8%; −11% sobre a v3 de 3.553) |
| Travessões | 0 | 0 |
| Moldes "Não é X. É Y" | 1 | 0 |
| Frases com 3 ou mais "que" | 1 | 0 |
| Negritos de frase inteira (teses) | 5 | 0 (rótulos curtos) |
| Meta-fraseado ("Antes de seguir…", "Já disse acima e repito", "Contados os elementos") | vários | 0 |
| Desvio-padrão do comprimento das frases | 10,8 | 10,4 |

Os números vêm do script de diagnóstico (`diag.py`), rodado em cada versão.

## 2. Problemas de voz corrigidos

- Cinco objeções com título em frase inteira e negrito viraram rótulos nominais curtos (por exemplo, "Interesse do fornecedor", "Par não comparável").
- O molde "A disputa não é sobre o princípio… É sobre…" foi reescrito em afirmação direta.
- Frases de organização do texto foram cortadas: "Antes de seguir…", "Já disse acima e repito", "Aqui está a tensão que eu não resolvo", "Contados os elementos".
- O paralelismo espelhado de quatro frases foi desfeito.
- Frases com três "que" aninhados foram divididas em frases com conteúdo próprio, sem fragmentação artificial de ritmo (princípio da fragmentação legítima).

## 3. Rigor: correções de conteúdo

- **Contagem inconsistente.** O original dizia "três respostas", "quatro respostas" e tinha cinco linhas na tabela. Ficou "Quatro respostas e um pedido".
- **Cláusula da Kaiser.** A conclusão sobre o que o contrato cobre agora está marcada como leitura da carta ("Pelo que a carta descreve…"), porque não li a proposta do sindicato nem a nova proposta da Kaiser.
- **Escobar et al. (NEJM 2020).** Os 15,8% e 20,4% são números brutos de um estudo observacional com implantação escalonada. Foi acrescentado o risco relativo ajustado de 0,84. A citação "Escobar e colegas" virou "Escobar et al.". Conferido em PMC7787261.
- **Associação ou sindicato.** Uso uniforme de "sindicato".
- **Base da Bloom.** A paráfrase "enviesada para quem já se preocupa com o tema" extrapolava a fonte e foi trocada pela citação "leans toward organizations that chose to deploy us".
- **Duração da greve.** Registrado em nota que parte da cobertura fala em 24 horas, enquanto as duas partes falam em 48.
- **Capítulo 4 do livro.** Conferido na 2ª edição (outubro de 2026): os quatro parâmetros estão na seção 4, e o quarto se chama "custo de erro". O artigo usa esse termo.

## 4. Estrutura: repetição cortada

- A cautela de abertura (um parágrafo) virou duas frases. O conteúdo foi para as Objeções.
- Os 35 bilhões de lucro e a citação sobre a base da Bloom foram para as objeções correspondentes.
- A tabela de cinco linhas virou um parágrafo, mantendo os parágrafos de Kaiser/Escobar e Anthropic.
- O parágrafo de março foi comprimido em duas frases.
- A "segunda tensão, menor" sobre Elish foi removida.
- As recomendações caíram de cinco para três públicos.
- Detalhes de baixo valor saíram: cargos dos signatários da carta, resposta da Kaiser sobre "human assessment", divisão sul/norte da Califórnia.

## 5. Contribuições novas (marcadas como hipóteses no texto)

1. **Complacência por sucesso.** A fadiga de alarme não se explica só por volume. O histórico de acertos também baixa a guarda: a meta aposentada em 2005 por "atenção suficiente" e a sessão boa seguida da sessão fraca na peça. A hipótese é que aprovar 97% dos pedidos faz o mesmo.
2. **Direito individual de parar restrito a uma classe de ação.** O modelo é a coordenação de intimidade no audiovisual: papel nomeado, ensaio prévio e direito de parar só para um tipo de cena de custo pessoal irreversível. Aplicado à IA: direito de recusar reservado às ações irreversíveis, com protocolo e responsável designados de antemão.
3. **Direção do interruptor.** Quem tem licença e responsabilidade pessoal pede o interruptor que desliga a máquina. Quem vê o nome numa revisão de segurança, mas raramente num processo, desliga o humano. Os dados lidos não testam isso, e o texto diz.

## 6. Experiência da autora (não verificada em fonte externa)

O episódio da peça e as práticas de teatro, audiovisual e cena de intimidade são relatos da autora. O episódio é caso único, com causas concorrentes (segunda sessão da semana, cansaço, chuva), e o texto o apresenta como leitura. Isso consta na nota de verificação.

## 7. Pendências e sugestões não aplicadas

- **ISA-18.2 / IEC 62682 (shelving de alarmes).** Pode servir de analogia industrial para "desligar com registro". Não li a norma, só o resumo da ISA, e as exigências de prazo e retorno automático que citei vêm de implementações de fornecedores, não do padrão. Por isso não entrou no texto.
- **Normas de segurança da informação.** Procurar nelas um contraexemplo para a objeção "Par não comparável".
- **Terminologia entre artigos.** "Onde a regra não chega" chama o quarto parâmetro de "custo do pior caso". O livro (2ª edição) usa "custo de erro". Harmonizar quando esse artigo for revisado.
- **Resultado da greve (21 a 23 dez.).** Verificar após o fim e, se mudar a leitura, atualizar a objeção "Resultado em aberto".
- **Corte adicional possível.** O parágrafo da carta da Kaiser (citação da cláusula) é o único lugar que mostra o que o contrato diz. Cortar só se o leitor aceitar a conclusão sem ver a fonte.

## 8. Fontes principais

Bloom's Atlas 2026; Anthropic (post de engenharia de 25 mar. e anúncio de 7 ago. 2026); Joint Commission (Sentinel Event Alert nº 50, R3 Report nº 5, NPG.01.05.01); Escobar et al., NEJM 2020 (PMC7787261); Elish, 2019; National Nurses United (18 dez. 2026); mensagem da Kaiser às enfermeiras (15 dez. 2026). Lista completa na seção Referências do artigo final.
