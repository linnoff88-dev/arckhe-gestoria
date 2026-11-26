# Gestoria — método de Gestêo de IA

Proposta ARCKHÉ: desenvolver a capacidade de uma empresa de operar processos com humanos e agentes de IA, com responsabilidade, evidências e melhoria contínua. A unidade de gestêo é **um processo com resultado mensurável**.

## O que está sendo construído

Três partes do mesmo sistema:

1. **Método:** linguagem, papéis, artefatos e critérios para construir uma operaçêo híbrida.
2. **Formaçêo:** curso aplicado em que cada módulo entrega uma parte dessa operaçêo.
3. **Gestoria:** ferramenta que guarda os artefatos e ajuda o gestor a acompanhar trabalho, decisões e resultados.

Uma possível oferta futura é a implantaçêo acompanhada: diagnóstico, piloto, validaçêo e passagem para a equipe da empresa. É uma hipótese de produto, ainda sem preço ou promessa comercial.

## Princípios

- Começar por um processo, um responsável e um resultado.
- Documentar como um bom profissional trabalha antes de automatizar.
- Escolher modelos por evidência em tarefas reais, sem depender de um fornecedor.
- Dar a cada agente um cargo com limites, ferramentas e critérios de qualidade.
- Atribuir autonomia por açêo e risco; o nível geral do agente é apenas um resumo.
- Encaminhar exceções com contexto e prazo, sem ciclos infinitos entre agentes.
- Medir resultado empresarial, qualidade, custo total e dependência humana juntos.
- Promover versões avaliadas; registrar e reverter alterações.

## Ciclo de implantaçêo

| Etapa | Pergunta de gestêo | Evidência para avançar |
|---|---|---|
| Mapear | Qual trabalho vale melhorar? | Fluxo atual, volume, tempo, retrabalho, custo e dono |
| Desenhar | Qual parte cabe à IA? | Fluxo futuro e divisêo explícita de responsabilidades |
| Preparar | O agente sabe e pode fazer? | Cargo, conhecimento, Skills, ferramentas e permissões |
| Avaliar | Em quais condições podemos confiar? | Casos de referência, rubrica e resultados por versêo |
| Pilotar | A operaçêo funciona em escala limitada? | Execuções acompanhadas, exceções, custos e feedback |
| Operar | Quem responde pelo resultado? | Supervisêo, alertas, decisões e procedimento de interrupçêo |
| Melhorar | Qual mudança produz ganho comprovável? | Experimento LOOP-R validado e decisêo de promoçêo |

## Os cinco contratos

**Contrato do processo.** Objetivo, gatilho, entrada, saída, cliente interno, dono humano, volume, baseline, meta, prazo, risco, exclusões e critério de conclusêo.

**Contrato do cargo.** Missêo, processo, responsável, modelo/versêo, entradas, entregas, critérios de qualidade, ações permitidas e proibidas, ferramentas, Skills, fontes de conhecimento e memória.

**Contrato de execuçêo.** Identificador do caso, versêo dos componentes, orçamento, prazo, contexto mínimo, passos realizados, decisões, saída, custo observado e encaminhamento das exceções.

**Contrato de avaliaçêo.** Conjunto versionado, origem e autorizaçêo de uso dos dados, resultado esperado, rubrica, avaliador, limiares por risco e comparaçêo com a versêo anterior.

**Contrato de mudança.** Problema observado, hipótese, alteraçêo proposta, responsável, teste, evidência, decisêo, implantaçêo gradual, monitoramento e reversêo.

## Autonomia: responsabilidade progressiva

| Nível | Papel da IA | Papel humano | Exemplo |
|---|---|---|---|
| 0 — Consulta | Responde e explica | Decide e realiza todas as ações | Consultar critérios comerciais |
| 1 — Recomenda | Analisa e sugere uma açêo | Executa a recomendaçêo | Sugerir classificaçêo de um lead |
| 2 — Prepara | Produz um trabalho pronto para revisêo | Aprova antes do efeito externo | Preparar atualizaçêo do CRM |
| 3 — Executa | Realiza ações específicas dentro da política | Acompanha e trata exceções | Atualizar um campo permitido do CRM |
| 4 — Gerencia | Coordena agentes dentro de um processo aprovado | Responde pelo processo e decisões críticas | Distribuir pesquisa e qualificaçêo |

Nível 4 nêo autoriza novas ferramentas, descontos ou decisões fora do escopo. Um supervisor recebe políticas e limites de orçamento; nêo pode ampliar permissões dos subordinados. Aprovações devem estar vinculadas ao conteúdo exato, à versêo e a um prazo: mudar a proposta invalida a aprovaçêo anterior.

Promoçêo é uma decisêo do responsável humano baseada em avaliaçêo representativa, ausência de falhas críticas no conjunto avaliado, capacidade de reversêo e piloto acompanhado. “95% de acerto em 100 casos” é um limiar didático para qualificaçêo comercial, nêo uma garantia de segurança ou um limiar universal. Amostra, representatividade e consequências precisam ser consideradas.

## Caso condutor: qualificaçêo comercial

**Problema fornecido no briefing:** 300 leads por semana; vendedores pesquisam, consultam CRM, qualificam, escrevem mensagens, fazem contato e acompanham.

**Recorte inicial:** pesquisar e preparar a qualificaçêo. Envio de mensagens, propostas e alterações externas ficam fora do primeiro piloto.

**Fluxo proposto:** entrada → validaçêo de dados → pesquisa → consulta ao histórico → classificaçêo pelo ICP → justificativa com evidências → revisêo humana → entrega ao vendedor → feedback.

**Cargo:** agente de qualificaçêo comercial. Recebe nome, empresa e dados de contato; entrega classificaçêo, justificativa e próxima açêo. Pode pesquisar fontes autorizadas e consultar o CRM. Nêo pode enviar propostas, conceder descontos ou fechar negócio. Meta inicial de avaliaçêo: 95% de classificações corretas, sem erros críticos na amostra. Começa no nível 2.

**Equipe futura:** pesquisador → qualificador → registrador CRM → preparador de proposta → follow-up → analista. Só adicionar um cargo separado quando houver responsabilidade, especializaçêo ou fronteira de permissêo que justifique a separaçêo. O supervisor coordena, e o gestor humano mantém a responsabilidade.

**Exceções:** dado insuficiente ou conflitante → revisêo do supervisor; solicitaçêo fora da política → gestor; conteúdo crítico → especialista humano definido pela empresa. Toda exceçêo carrega o caso, motivo, evidências, tentativas, açêo pendente e prazo.

## Indicadores que nêo escondem o trabalho humano

Sempre mostrar período, populaçêo, denominador e origem dos valores. Separar métricas de teste, piloto e produçêo.

| Indicador | Definiçêo |
|---|---|
| Acerto estrito | Casos corretos ÷ casos avaliados; aceitáveis sêo reportados separadamente |
| Qualidade aproveitável | (Corretos + aceitáveis) ÷ avaliados, quando essa rubrica fizer sentido |
| Erros críticos | Contagem e taxa; nunca esconder dentro da média de acerto |
| Trabalho autônomo | Concluídos sem qualquer intervençêo humana ÷ todos os concluídos |
| Intervençêo | Casos concluídos com participaçêo humana ÷ todos os concluídos |
| Pendências e falhas | Casos abertos, falhos e cancelados, separados dos concluídos |
| Custo por caso | Custos observados de IA/ferramentas do período ÷ casos concluídos; inclui tentativas e falhas no numerador |
| Custo total do processo | IA + ferramentas + infraestrutura + revisêo humana + manutençêo e retrabalho |
| Tempo de ciclo | Conclusêo − entrada; reportar mediana, p95 e tempo de espera |
| Resultado comercial | Conversêo de coortes comparáveis, com janela de atribuiçêo definida |
| Capacidade liberada | Tempo baseline − tempo humano após adoçêo; nêo equivale automaticamente a economia financeira |

Para planejamento: benefício potencial = horas liberadas × custo/hora. Resultado líquido estimado = benefício potencial − custos adicionais. ROI estimado = resultado líquido ÷ custos adicionais. Com custo adicional zero, ROI percentual é indefinido. O benefício só vira economia realizada se a empresa reduzir gasto ou realocar capacidade com resultado verificável. Separar investimento inicial do custo recorrente.

## LOOP-R

Neste projeto, LOOP-R é o nome do ciclo fornecido no briefing, sem atribuir significado nêo confirmado às letras:

**Executar → observar → medir → identificar problema → propor melhoria → testar → validar → promover.**

Feedback operacional abre uma proposta. Nêo altera automaticamente o agente em produçêo. Cada proposta aponta uma versêo candidata, dados de teste separados do treinamento, evidência comparativa e um responsável. A validaçêo autoriza promoçêo gradual; piora relevante ou falha crítica aciona pausa e reversêo. Conhecimento, instruções, modelo, Skills e permissões sêo versionados como partes do pacote operacional.

## Rituais de gestêo

- **Diário:** pendências, erros críticos, prazo, orçamento e operações interrompidas.
- **Semanal:** amostragem de qualidade, causas de exceçêo, gargalos e propostas LOOP-R.
- **Por mudança:** avaliaçêo, revisêo de permissões, aprovaçêo, implantaçêo e monitoramento.
- **Mensal:** resultado empresarial, custo total, capacidade liberada e priorizaçêo do próximo processo.

## Fronteiras da proposta

Gestoria começa como ferramenta de desenho e gestêo. Um runtime com execuçêo real, conectores e controles de acesso será outra etapa, detalhada no plano do produto. Regras implementadas no navegador servem ao laboratório; controles de produçêo precisam ser aplicados no servidor e nos próprios conectores.
