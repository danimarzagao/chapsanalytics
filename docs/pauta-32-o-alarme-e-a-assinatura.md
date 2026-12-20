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
