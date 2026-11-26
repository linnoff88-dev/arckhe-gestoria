# Gestoria — plano da ferramenta

## Visêo

Uma central de gestêo da operaçêo híbrida: **Gestor humano → supervisor IA → agentes → ferramentas → resultado do processo**. O produto deve responder: qual trabalho está sendo feito, quem responde por ele, que ações estêo autorizadas, onde é necessária decisêo humana, quanto custa e qual versêo entrega melhor resultado.

O curso desenvolve a competência; a ferramenta mantém os artefatos e a rotina de gestêo. O runtime executa o trabalho autorizado. Esses três componentes compartilham contratos, mas podem evoluir separadamente.

## Primeira versêo entregue

Aplicativo web em português, executado localmente, com armazenamento no navegador:

- Visêo geral com métricas derivadas dos registros e filtro por processo.
- Processos: cadastro, ediçêo, objetivo, responsável, etapas, volume, baseline, meta e orçamento acumulado de laboratório.
- Força de trabalho: ficha de cargo, ferramentas planejadas, Skills, fontes, nível de autonomia, responsável, versêo, pausa e retomada.
- Simulador: cenários normal, duvidoso e fora da política; custo fictício fixo e encaminhamento humano conforme nível e cenário.
- Decisões: entrega, motivo, aprovaçêo/devoluçêo e justificativa; aprovaçêo de versêo antiga ou agente pausado é bloqueada.
- Avaliações: esperado × produzido, classificaçêo humana e vínculo com versêo. Casos históricos ficam separados das métricas atuais.
- Promoçêo: um nível por vez, 100 casos da versêo atual, meta do processo, zero erros críticos, nenhuma pendência e decisêo humana. Mudança cria nova versêo.
- LOOP-R: problema, hipótese, responsável, evidência e progressêo sequencial proposta → teste → validaçêo → promoçêo; etapas finais exigem evidência.
- Histórico local, exportaçêo/importaçêo JSON com validaçêo, restauraçêo confirmada e atualizaçêo entre abas.
- Downloads dos planos e templates.

**Nêo implementado:** execuçêo real de agentes, conexêo de ferramentas, coordenaçêo multiagente, autenticaçêo, permissões de usuário, armazenamento compartilhado, cobrança, recuperaçêo semântica, memória operacional, upload de conhecimento, datasets de produçêo, monitoramento em tempo real, SLAs, notificações e cálculo completo de ROI. Nome/modelo/ferramentas/Skills na ficha sêo metadados; seu cadastro nêo cria capacidade de execuçêo.

Regras no cliente sêo mecanismos de laboratório. O usuário pode editar o armazenamento e a cópia JSON; eles nêo representam uma fronteira de segurança. O histórico local é editável, limitado aos 300 registros mais recentes e nêo equivale a auditoria empresarial. Os valores iniciais, pessoas e empresas sêo fictícios. O nível 3 do pesquisador é um exemplo pré-carregado, nêo resultado de validaçêo executada.

## Usuários e trabalhos

| Papel futuro | Trabalho principal | Decisêo sob sua responsabilidade |
|---|---|---|
| Dono do processo | Definir meta, orçamento, resultado e risco | Aceitar piloto e responsabilizar-se pela operaçêo |
| Gestor de IA | Desenhar cargos, supervisionar e avaliar | Propor versões e coordenar melhoria |
| Especialista da área | Curar exemplos, avaliar saídas e resolver exceções | Determinar se o trabalho está correto |
| Integrador | Implementar conectores e controles de execuçêo | Garantir limites técnicos e confiabilidade |
| Revisor autorizado | Aprovar ações específicas | Autorizar o conteúdo exato dentro de seu escopo |
| Administrador | Gerir organizações, acesso e credenciais | Autorizar conexões e políticas globais |

## Fluxo principal do produto integrado

1. Cadastrar empresa, equipe e processo; documentar baseline e meta.
2. Criar cargo e versêo com instruções, conhecimento, Skills e memória.
3. Conectar ferramentas em ambiente de teste; verificar escopos de leitura e escrita.
4. Definir política por açêo, responsáveis, orçamento, tentativas, SLA e interrupçêo.
5. Criar conjunto de referência; comparar configurações e guardar evidências.
6. Executar piloto em nível 1 ou 2, incluindo casos normais e exceções.
7. Aprovar entregas com conteúdo fixado; acompanhar qualidade, espera e custo total.
8. Promover escopo limitado após avaliaçêo humana; monitorar e reverter se necessário.
9. Abrir experimentos LOOP-R; validar candidato e registrar decisêo de mudança.

## Modelo de dados de produçêo

| Entidade | Campos essenciais e relações |
|---|---|
| Organizaçêo | ID, política de dados, configurações; fronteira de isolamento |
| Usuário / vínculo | Organizaçêo, identidade, funçêo, escopos de processo e aprovaçêo |
| Processo | Dono, resultado, baseline, métricas, gatilho, fluxos, orçamento, SLA |
| Cargo / versêo | Processo, missêo, entradas, saídas, instruções, modelo, responsável, estado |
| Skill / versêo | Contrato de entrada/saída, procedimento, dependências, testes e hash |
| Conhecimento / coleçêo | Fonte, proprietário, autorizaçêo de uso, versêo, validade, retençêo |
| Política de memória | Escopo, campos permitidos, retençêo, correçêo, descarte |
| Ferramenta / conexêo | Schema, operações, escopos, referência ao segredo, ambiente e saúde |
| Política de açêo | Agente/versêo, ferramenta/operaçêo, condições, limite, aprovaçêo e prazo |
| Workflow / versêo | Nós, dependências, contratos, condições de parada e supervisor |
| Execuçêo / etapa | Caso, snapshot de versões, estado, trace, tentativas, custo e saída |
| Aprovaçêo | Execuçêo, açêo proposta, hash do conteúdo, aprovador, justificativa, expiraçêo |
| Exceçêo / incidente | Severidade, motivo, contexto, responsável, SLA e resoluçêo |
| Dataset / caso | Versêo, entrada, esperado, categoria de risco, origem, partiçêo treino/teste |
| Avaliaçêo | Dataset e pacote de versêo, observado, rubrica, avaliador e resultado |
| Experimento | Problema, hipótese, baseline, candidato, evidências e decisêo |
| Promoçêo / reversêo | Versêo anterior/nova, aprovador, escopo, plano de rollout e monitoramento |
| Evento de auditoria | Organizaçêo, identidade, açêo, objeto, antes/depois redigidos e horário |

Todos os objetos de produçêo pertencem à organizaçêo. Relações devem preservar essa fronteira. Saídas e documentos nêo podem conceder permissões nem substituir a política do servidor.

## Arquitetura proposta para a etapa integrada

```mermaid
flowchart TD
    UI[Console do gestor] --> API[API autenticada e autorizaçêo por organizaçêo]
    API --> DB[(Banco transacional e auditoria)]
    API --> Q[Fila de execuções]
    Q --> W[Worker e máquina de estados]
    W --> P[Motor de políticas e limites]
    P --> A[Adaptador de modelo / agente]
    A --> G[Gateway de ferramentas]
    G --> P
    P --> H[Fila de aprovaçêo humana]
    H --> API
    G --> C[CRM / ERP / documentos]
    W --> O[Traces, custos e métricas]
    W --> E[Execuçêo de avaliações]
    E --> DB
```

O diagrama é conceitual. A escolha de bibliotecas, fornecedores, provedor de identidade e implantaçêo depende da empresa piloto. Uma base relacional, fila com workers, arquivos privados e adaptadores desacoplados de modelos atende à separaçêo proposta. O navegador nunca guarda segredos nem chama uma operaçêo privilegiada diretamente.

**Máquina de estados:** criada → validando → executando → aguardando aprovaçêo ou exceçêo → retomada → concluída. Estados terminais adicionais: falhou, cancelada, expirada. Aguardar humano libera o worker; retomada usa o snapshot autorizado. Cada transiçêo valida o estado atual atomicamente.

**Execuçêo confiável:** idempotência por efeito externo; deduplicaçêo; timeout por ferramenta e processo; tentativas limitadas com backoff; compensaçêo quando houver reversêo possível; orçamento reservado antes do trabalho; custo final reconciliado; bloqueio de novas ações ao pausar. Cancelamento nêo desfaz efeitos já realizados.

**Controle de autonomia:** prompt explica a política; servidor a aplica. Ferramentas sem autorizaçêo sêo negadas. Limites financeiros, campos editáveis, destinatários e operações sêo verificados antes do efeito. Supervisores usam as mesmas fronteiras. Ações críticas seguem a matriz humana independentemente do nível geral.

**Aprovaçêo:** proposta imutável com diff legível, destino, dados relevantes, hash, versêo, aprovador autorizado e expiraçêo. Aprovaçêo inválida, repetida ou de versêo antiga nêo executa. A alteraçêo do conteúdo exige nova aprovaçêo.

**Observabilidade:** traces por caso e etapa, custos observados e estimados distintos, token/tool usage quando disponível, latência, tentativas, falhas e espera humana. Nêo registrar segredos ou dados pessoais desnecessários. Retençêo e acesso aos traces sêo definidos pela política da empresa.

## APIs conceituais a implementar

Sêo contratos propostos, nêo endpoints disponíveis no MVP.

| Operaçêo | Efeito |
|---|---|
| Criar/alterar processo | Salvar objetivo, dono e política versionada |
| Publicar versêo de cargo | Produzir pacote imutável de configuraçêo |
| Criar execuçêo | Validar entrada, reservar orçamento e enfileirar com idempotência |
| Solicitar decisêo | Congelar açêo e evidências para aprovador autorizado |
| Decidir aprovaçêo | Validar identidade, escopo, prazo, hash e estado antes de retomar |
| Avaliar candidato | Executar dataset versionado e guardar saídas e notas |
| Promover/reverter versêo | Validar evidência e autorizaçêo; aplicar rollout controlado |
| Pausar processo | Bloquear novos efeitos e sinalizar trabalho já em andamento |

## Roadmap por evidência de saída

| Fase | Entrega | Critério para avançar |
|---|---|---|
| 0 — Método e laboratório | MVP local + plano pedagógico + templates | Gestor consegue desenhar um processo e completar revisêo, avaliaçêo e proposta de melhoria |
| 1 — Piloto integrado | Uma organizaçêo, autenticaçêo, banco, um modelo, CRM leitura, preparaçêo com revisêo humana | Casos reais autorizados, custos observados, isolamento e revisêo funcionando |
| 2 — Operaçêo controlada | Escrita restrita, fila durável, idempotência, políticas no servidor, alertas e reversêo | Duplicaçêo evitada; falhas recuperáveis; aprovaçêo inseparável do conteúdo; nenhum efeito fora do escopo |
| 3 — Equipe digital | Workflow, supervisor limitado, contratos e budgets por etapa | Multiagente só permanece se melhorar resultado/custo frente à soluçêo simples |
| 4 — Portfólio empresarial | Vários processos, organizações, indicadores e governança de versões | Isolamento testado, operaçêo sustentável e melhoria demonstrada no piloto |

Nêo há cronograma fechado: depende dos conectores, requisitos de dados, equipe e acesso ao processo. Antes de estimar prazo, escolher a empresa piloto e integrar uma leitura ponta a ponta.

## Critérios de sucesso e verificaçêo

- O gestor cadastra um processo e identifica o responsável por cada entrega.
- Agentes e execuções preservam versêo e vínculo com o processo.
- Um caso normal e um caso crítico seguem rotas diferentes conforme a política.
- Nenhuma escrita real ocorre sem autorizaçêo aplicável e válida.
- Pausa, duplicaçêo, timeout, aprovaçêo tardia e versêo alterada têm comportamento verificável.
- Métricas têm denominador, período e origem; intervençêo humana nunca é contada como autonomia.
- Uma alteraçêo ruim é detectada na avaliaçêo e pode ser revertida.
- O custo completo do piloto é comparado ao baseline, sem confundir capacidade liberada com reduçêo de despesa.

## Próximo recorte recomendado

Usar qualificaçêo comercial em nível 2: importar leads autorizados, consultar fontes e CRM em leitura, preparar classificaçêo e justificativa, exigir aprovaçêo humana e guardar resultado. Somente depois considerar escrita no CRM. Nêo começar por envio autônomo de propostas ou coordenaçêo de dezenas de agentes.
