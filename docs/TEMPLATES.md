# Gestoria — templates de trabalho

Copie um template por processo ou artefato. Substitua os campos entre colchetes. Use dados autorizados, anonimizados ou sintéticos, identificando a origem.

## 1. Canvas de processo

- Nome / área: [ ]
- Dono humano / substituto: [ ]
- Problema e cliente da entrega: [ ]
- Resultado empresarial: [ ]
- Gatilho / entradas obrigatórias: [ ]
- Saída e critério de conclusêo: [ ]
- Fluxo atual: [ ]
- Volume / período / origem: [ ]
- Tempo humano por caso / espera / retrabalho: [ ]
- Custo atual e premissas: [ ]
- Indicador, denominador, baseline, meta e prazo: [ ]
- Recorte do piloto / exclusões: [ ]
- Fluxo futuro e pontos humanos: [ ]
- Riscos, exceções e condiçêo de interrupçêo: [ ]

## 2. Ficha de cargo digital

- Nome / processo / versêo: [ ]
- Missêo: [ ]
- Responsável humano: [ ]
- Recebe: [ ]
- Entrega: [ ]
- Critérios de qualidade: [ ]
- Pode: [ações concretas]
- Nêo pode: [ações concretas]
- Conhecimento / fontes / validade: [ ]
- Skills e versões: [ ]
- Ferramentas e operações autorizadas: [ ]
- Modelo / configuraçêo / alternativa: [ ]
- Memória: [campos, escopo, duraçêo, quem corrige]
- Nível geral e matriz de ações: [ ]
- Limite de custo / prazo / tentativas: [ ]
- Quando escalar / para quem / com quais evidências: [ ]
- Avaliaçêo exigida / dono da promoçêo: [ ]

## 3. Skill reutilizável

- Nome / versêo / dono: [ ]
- Use quando: [gatilho]
- Nêo use quando: [exclusões]
- Entradas obrigatórias: [ ]
- Fontes e ferramentas permitidas: [ ]
- Procedimento: [passos verificáveis]
- Saída estruturada: [campos e exemplos]
- Critérios de sucesso: [ ]
- Falhas e encaminhamento: [ ]
- Exemplo bom / exemplo ruim: [ ]
- Casos de teste distintos dos exemplos: [ ]

## 4. Matriz de autonomia por açêo

| Açêo | Ferramenta | Condições / limites | Nível | Aprovaçêo | Responsável | Expiraçêo / reversêo |
|---|---|---|---|---|---|---|
| [Consultar histórico] | [CRM leitura] | [Somente registros do processo] | [3] | [Dispensada no escopo] | [Gestor] | [Sem escrita] |
| [Atualizar classificaçêo] | [CRM escrita] | [Somente campo aprovado] | [2] | [Conteúdo exato] | [Revisor] | [Prazo e valor anterior] |

Exemplos sêo propostas de laboratório, nêo autorizações reais.

## 5. Contrato de ferramenta

- Nome / ambiente / proprietário: [ ]
- Operaçêo e efeito externo: [ ]
- Schema de entrada / saída: [ ]
- Credencial: [referência segura; nunca o segredo]
- Escopo permitido: [ ]
- Campos/destinos/valores proibidos: [ ]
- Aprovaçêo e hash do conteúdo: [ ]
- Timeout / tentativas / limite de custo: [ ]
- Chave de idempotência: [ ]
- Tratamento de erro / compensaçêo: [ ]
- Evidência da açêo / retençêo: [ ]

## 6. Caso de avaliaçêo

- ID / dataset / versêo / origem: [ ]
- Partiçêo: [treino, desenvolvimento ou teste reservado]
- Categoria: [rotina, fronteira, dados insuficientes, conflito, risco crítico]
- Agente e pacote de configuraçêo: [ ]
- Entrada autorizada: [ ]
- Resultado esperado: [ ]
- Resultado produzido: [ ]
- Rubrica: [critérios observáveis]
- Classificaçêo: [correto / aceitável / incorreto / erro crítico]
- Justificativa e evidência: [ ]
- Avaliador / data: [ ]
- Custo / duraçêo / intervençêo: [ ]

Nêo multiplicar um exemplo repetido para alcançar a quantidade mínima de casos. Curar diversidade, reservar teste e revisar resultados controversos com especialista.

## 7. Pacote de exceçêo

- Caso / processo / agente / versêo: [ ]
- Açêo pendente e seu conteúdo: [ ]
- Motivo / severidade: [ ]
- Evidências e fontes: [ ]
- Tentativas já realizadas: [ ]
- Responsável / prazo / escalonamento: [ ]
- Recomendaçêo, com limites: [ ]
- Decisêo humana e justificativa: [ ]
- Efeito autorizado / execuçêo confirmada: [ ]
- Aprendizado proposto: [ ]

## 8. Experimento LOOP-R

- Problema observado e casos de origem: [ ]
- Indicador e baseline: [ ]
- Causa provável / hipótese: [ ]
- Mudança candidata e versões afetadas: [ ]
- Dono: [ ]
- Teste, conjunto reservado e comparaçêo: [ ]
- Métrica primária / limites de qualidade, custo e risco: [ ]
- Resultados, tamanho da amostra e limitações: [ ]
- Decisêo: [rejeitar, revisar, validar ou promover]
- Justificativa / aprovador / data: [ ]
- Implantaçêo gradual / monitoramento: [ ]
- Critério e procedimento de reversêo: [ ]

## 9. Parecer econômico

- Período e volume comparável: [ ]
- Tempo humano baseline: [volume × minutos ÷ 60]
- Tempo humano novo: [revisêo + exceções + manutençêo + retrabalho]
- Capacidade liberada em horas: [baseline − novo]
- Valor potencial da capacidade: [horas × custo/hora]
- Custos de IA, ferramentas, infraestrutura e operaçêo: [ ]
- Investimento inicial separado: [ ]
- Resultado líquido estimado: [valor potencial − custos adicionais]
- ROI estimado: [resultado líquido ÷ custos adicionais; indefinido se zero]
- Economia efetivamente realizada / resultado de realocaçêo: [evidência ou ainda nêo observado]
- Incertezas, intervalo e decisêo: [ ]

## 10. Revisêo semanal do gestor

1. O resultado empresarial melhorou frente ao baseline comparável?
2. Qualidade, erros críticos e exceções mudaram?
3. Quanto trabalho humano foi necessário e onde?
4. Qual foi o custo completo, incluindo tentativas e retrabalho?
5. Que processos ou agentes precisam de pausa ou menor autonomia?
6. Qual hipótese de melhoria merece teste nesta semana?
7. Quem é responsável por cada açêo e quando será revisada?
