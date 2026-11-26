# Gestoria

**�Y?��Y?� [Português](README.md) · �Y?��Y?� [English](README.en.md) · �Y?��Y?� [Español](README.es.md)**

Método, plano de formaçêo ARCKH� e laboratório web de Gestêo de IA. A unidade de trabalho é **um processo empresarial com resultado mensurável**.

**[Abrir ferramenta](https://linnoff88-dev.github.io/ · **[Guia de uso](https://linnoff88-dev.github.io/ · **[Plano do curso](https://linnoff88-dev.github.io/

�YZ� Vídeo: https://www.youtube.com/watch?v=EtBGK2Hgz9E

## Abrir a ferramenta

Requer Node.js 22.12+ ou 24+ e npm.

```bash
npm install
npm run dev
```

Abra o endereço informado pelo Vite (normalmente `http://localhost:5173`). Para gerar os arquivos estáticos:

```bash
npm run build
npm run preview
```

O diretório `dist/` é a saída de produçêo. `npm run build` gera a versêo para a raiz de um domínio. `npm run build:pages` configura a base `/gestoria/` e inclui guia e capa. O workflow `.github/workflows/pages.yml` publica esse pacote no GitHub Pages a cada push em `main`.

## Documentos

- [Plano do curso](docs/PLANO-CURSO.md): 10 módulos, 60 horas propostas, aulas, laboratórios, entregas e projeto final.
- [Método](docs/METODO.md): contratos, cargos digitais, autonomia, métricas e LOOP-R.
- [Plano do produto](docs/PLANO-PRODUTO.md): escopo, arquitetura, dados, fases e critérios de evoluçêo.
- [Templates](docs/TEMPLATES.md): modelos para aplicar o método a uma operaçêo.

Os quatro documentos também podem ser baixados na tela **Método e curso**.

## Roteiro de uso

1. Abra **Processos** e examine o exemplo de qualificaçêo comercial ou crie um processo.
2. Em **Força de trabalho**, crie um cargo, indique seu responsável, escopo e autonomia inicial.
3. Na **Visêo geral**, selecione o processo e simule um caso normal, duvidoso ou fora da política.
4. Abra **Decisões humanas**, revise a saída e registre aprovaçêo ou devoluçêo com justificativa.
5. Em **Avaliações**, registre casos distintos com esperado, produzido e classificaçêo humana.
6. Abra a ficha do agente para consultar os critérios de promoçêo. A aprovaçêo promove um nível e cria nova versêo; avaliações históricas continuam visíveis.
7. Em **Melhoria contínua**, registre uma hipótese e avance o experimento com evidências.
8. Em **Dados do laboratório**, exporte seu trabalho em JSON. Importaçêo e restauraçêo substituem o espaço atual após confirmaçêo.

## Limites desta versêo

�? um **MVP local de gestêo com simulador didático**, sem backend e sem chamada a modelos. Nêo conecta CRM, ERP, e-mail ou MCP. Ferramentas, modelo, Skills e conhecimento na ficha sêo descrições planejadas, nêo integrações ativas.

Os exemplos iniciais sêo fictícios. Cada nova simulaçêo usa R$ 0,38 e 42 segundos como valores didáticos, sem cobrança. Indicadores sêo calculados sobre o acumulado do laboratório: autonomia usa apenas casos concluídos; custo inclui tentativas pendentes/devolvidas; avaliações usam somente versões atuais. O indicador de acerto nêo equivale a validaçêo em produçêo.

Dados ficam no `localStorage` deste navegador e origem (`gestoria.workspace.v1`). Nêo há identidade autenticada, isolamento por empresa, backup automático, autorizaçêo real ou auditoria imutável. O histórico local conserva até 300 eventos. Nêo inserir segredos ou informações sensíveis. Exportações sêo editáveis; regras de produçêo precisam ser aplicadas no servidor.

Uma importaçêo é validada quanto a versêo, tipos, limites, IDs e relações; campos desconhecidos sêo descartados. Arquivos têm limite de 5 MB. Dados locais inválidos sêo preservados e bloqueiam gravações até recuperaçêo/importaçêo/restauraçêo. Se outra aba alterar os dados, formulários abertos sêo fechados para evitar sobrescrita.

O curso está planejado; aulas completas, vídeos, páginas de apostila e dataset revisado de 100 casos ainda nêo foram produzidos. O roadmap descreve a passagem deste laboratório para uma operaçêo real.

## Verificaçêo

```bash
npm test
npx playwright install chromium
npm run test:e2e
npm run build
```

Testes de domínio verificam métricas, orçamento, autonomia, revisêo, promoçêo e importaçêo. Testes de navegador cobrem o fluxo de cadastro até avaliaçêo, persistência, LOOP-R, importaçêo, conteúdo HTML tratado como texto, recuperaçêo de dados inválidos, downloads e layouts desktop/mobile. Capturas sêo gravadas em `artifacts/`.

## Estrutura

```text
docs/               método, plano do curso, plano do produto e templates
src/domain.ts       regras de gestêo e validaçêo das cópias
src/seed.ts         exemplos fictícios iniciais
src/main.ts         telas, formulários e persistência local
src/style.css       interface responsiva
tests/              testes de domínio e navegador
```

---

Projeto adaptado da comunidade ARCKH� TDS - ARCKHÉe