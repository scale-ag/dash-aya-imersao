# CLAUDE.md — Dashboard Mayara Sansana · Imersão AYA (captação de leads)

> Lido automaticamente pelo Claude Code ao abrir o repositório. Mantenha atualizado.
> Repositório: `scale-ag/dash-aya-imersao` · Pages: `https://scale-ag.github.io/dash-aya-imersao/`

## Configuração do cliente

- **Cliente:** Mayara Sansana · **Produto:** Imersão AYA · captação por **landing page + Typeform**.
- **Modelo:** mesmo layout/abas de `scale-ag/dash-giaco-sdc-form7`
  (**Visão Geral · Meta Ads · Insights de IA** — ids internos `geral`/`meta`/`rel`),
  adaptado a funil de **landing page** (com Page Views) e **qualificação (MQL)**.
- **Leads:** planilha `1Vf3eKzzMHbjlhclyBhFHsm0q3Do1ZglHgWsBH1liuZ0` ("Importrange do Typeform"), **1ª aba** (`GID_LEADS = None`) —
  espelho via IMPORTRANGE da original `1Kjzuri6ftG0ih6_P5GPnJLJOXexXVUe9u77N1Hl5-XE` ("Imersão AYA - Inscrições", privada desde 09/12).
  Contatos antigos (05–07/11) vêm da aba `Historico_Leads_AYA` da MESMA planilha, se existir (`merge_historico`, por Token).
- **Meta Ads:** planilha `1CNkrp663XYeyi6pEH3_nn_nkAzLfdVTQwE9VlCthen4` ("Mayara sansana - AYA"), aba `Queries | AYA`, gid `0`.
  Se o gid configurado não tiver o cabeçalho esperado, o build tenta a 1ª aba e,
  se ainda assim não achar, **falha** (o Pages mantém a última versão boa).
- `TAX_FACTOR = 1.13806` (toggle "Imposto Meta" ligado por padrão).
- **Acesso às planilhas:** se o secret `GOOGLE_SA_KEY` (JSON da chave de uma conta de serviço Google) existir, o build lê
  as planilhas como essa conta (`google_token()` em `build.py`, escopo drive.readonly) — basta compartilhar cada planilha
  com o e-mail da conta de serviço como **Leitor**, sem link público. Sem o secret, usa o link público.
- O sandbox do agente costuma não alcançar `docs.google.com`; o runner do Actions alcança.

---

## Funil (landing page)

`Gasto → Impressões → Alcance → Cliques → Page Views → Leads → MQLs`, com
**CPM · Frequência · CTR · CPC · Connect Rate (PV ÷ Cliques) · CPV · ConvLP (Leads ÷ PV) ·
CPL · Tx MQL (MQLs ÷ Leads) · CPMQL**.

- **Page Views** = coluna `Landing Page Views` da aba de Queries.
- **Alcance** é a soma das linhas diárias por anúncio (o Meta não deduplica entre
  dias/anúncios), então a Frequência é uma média aproximada.
- **CPL/CPMQL só existem com gasto > 0** (`derive()` em `app.js`, `derived()` em
  `relatorio_lib.py`): lead sem mídia correspondente aparece com "-" (nunca "R$ 0,00").
- A coluna `Leads` da aba de Queries (contagem do Meta) **não** é usada — a fonte de
  verdade é a planilha de inscrições.
- **Todas** as campanhas da aba de Queries entram no gasto (inclusive a de
  distribuição/seguidores `E1-DIST`). Para ver só captação, filtre a campanha na aba Meta Ads.

## Regra de LEAD VÁLIDO (`build.py` → `lead_discard_reason`) — definida pelo gestor

1. `utm_medium` = `trafego-pago` (origem **pago**, `src="meta"`) ou `social`
   (origem **orgânica**, `src="social"`). Qualquer outro valor (vazio, macro
   `{{...}}`, etc.) são os testes feitos para validar a planilha → descartado;
2. nome, e-mail e WhatsApp preenchidos;
3. não é teste: e-mail em `TEST_EMAILS` (cadastros da equipe — ex. `ericktales18@gmail.com`,
   que fez testes **com** `utm_medium=trafego-pago`), nome/e-mail começando com
   `teste`/`test`, domínio de teste;
4. respostas com o mesmo `Token` do Typeform contam 1 vez.

**Visão Geral e Insights** = pago + social. **Meta Ads** = só pago (`metaScope`).

### MQL (lead qualificado)
Faturamento médio mensal (coluna **H**, "Qual é o faturamento médio mensal da
empresa?") **acima de R$ 50 mil** = faixa cujo **piso ≥ R$ 50 mil**
(`De R$ 50 mil a R$ 100 mil` em diante) — `faturamento_piso()`/`MQL_MIN_FATURAMENTO`.
Faixa não reconhecida conta como não-MQL e aparece como ATENÇÃO no log do build.

### Casamento leads × Meta Ads (pelas UTMs)
`utm_campaign` = `Campaign Name` · `utm_term` = `Ad Set Name` · `utm_content` = `Ad Name`
(sem diferenciar maiúsculas e ignorando espaços duplicados). `trk=1` quando a tripla
existe na aba de Queries. UTM vazia ou com macro não substituída (`{{campaign.name}}`)
vira `(sem UTM de campanha/conjunto/anúncio)`.

### Fuso horário
`Submitted At` do Typeform vem em **UTC sem offset** (`06/11/2026 10:41:19`,
dd/mm/aaaa). `parse_lead_datetime()` converte de `LEADS_TZ` (UTC) para `ACCOUNT_TZ`
(America/Sao_Paulo) antes de pegar o dia/hora. O `Day` do Meta entra como está.

## Arquitetura / arquivos

```
build/build.py            # lê os 2 CSVs (read-only), aplica a regra de lead válido/MQL, emite REGISTROS BRUTOS (leads[]/meta[]); render() costura os arquivos abaixo
build/template.html       # esqueleto HTML. Placeholders __STYLES__, __APP_JS__, __DATA_JSON__, __BUILD_ID__, __GENERATED_BRT__
build/identidade-visual.css  # TODAS as cores (tema claro/escuro)
build/estilos.css         # layout/componentes
build/app.js              # lógica + renderização (KPIs, funil, tabelas, filtro cruzado, period-picker, heatmap, Insights)
build/relatorios.json     # Insights de Tráfego por período — VERSIONADO; hoje {} (Routine não criada)
build/relatorios_dados.json      # números brutos por período (insumo da Routine) — não lido pelo site. Hoje {}.
build/relatorio_lib.py           # datas/agregação compartilhadas (usada por coletar_dados_relatorio.py)
build/coletar_dados_relatorio.py # gera relatorios_dados.json (só números) — roda no briefing.yml (agendamento DESLIGADO)
build/GUIA-RELATORIOS.md            # formato dos Insights
build/GUIA-INTERPRETACAO-METRICAS.md # regras de diagnóstico por métrica
.github/workflows/deploy.yml    # roda build.py e publica no Pages (workflow_dispatch + schedule + push)
.github/workflows/briefing.yml  # roda coletar_dados_relatorio.py (só workflow_dispatch por enquanto)
dist/index.html           # saída gerada (gitignored; o Actions reconstrói)
SETUP-CRON.md             # valores exatos do cron-job.org
```

Registro de lead: `{d,h,src,orig,camp,adset,ad,trk,q,fat,fatv,papel,comp,desafio,nm,em,ph}`.
Registro de meta: `{d,camp,adset,ad,sp,im,cl,rc,pv}`.

## Especificação funcional

1. **Visão Geral** — funil (7 etapas); evolução diária (Leads/MQLs barras · Gasto · CPL · CPMQL)
   + tabela diária com heatmap (`DAILY_COLS`: Data · Dia · Gasto · CPM · CTR · CPC · Connect · ConvLP ·
   Leads · CPL · Tx MQL · MQLs · CPMQL); 10 KPIs secundários; 8 distribuições (faturamento
   com MQL em verde, conjunto, papel na empresa, desafio comercial, MQLs por anúncio/conjunto,
   origem, comportamento do faturamento em 12 meses).
2. **Meta Ads** — só tráfego pago; funil; combinação diária; indicadores por dia (CPM/CTR ·
   Connect/ConvLP · CPL/CPMQL); leads por anúncio; donut ConvLP; compilado de anúncios; 3 tabelas
   hierárquicas Campanha → Conjunto → Anúncio com gráfico de CPL (linha cheia) e CPMQL (tracejada) por dia, legenda com CPL · CPMQL; lista de leads (mascarada).
3. **Metas & Pacing** (`pace`) — metas do briefing (`build.py::PLANO`): 100 vagas (super 150),
   Fase 1 03/11–31/12 (70/105), Fase 2 01/01–05/02 (30/45), verba R$ 70.000 de 03/11 a 23/02,
   custo por venda alvo = verba ÷ vagas. **Não segue o filtro de período** (sempre início do plano → hoje).
   Verba planejada = `orcamento_mensal` ou, se `None`, linear por dia (R$ 619,47). Curva de vagas =
   média simples por fase. Ritmos/projeções = média dos últimos 7 dias **fechados** (hoje entra só no
   acumulado). Vendas: planilha de vendas de ingresso (ver **Vendas de ingresso**), com o CRM como reserva.
   "Quanto investir por dia": saldo da verba ÷ dias restantes no formato do plano (com e sem imposto),
   KPIs, curvas acumuladas (verba · vagas · leads/MQLs), metas por fase, verba por mês, pacing diário.
4. **Insights de IA** — espelha a Visão Geral + Metas (CPL, CPMQL, volume mínimo, N dias) +
   Top Anúncios (ordem: MQLs → leads → CPL; status pelo CPL) + Insights de Tráfego.

**Extras:**
- **Caminho 1 × Caminho 2** (aba Meta Ads, `renderCaminhos`): `cam` = `lp` | `form` | `ni` | `org` em leads e meta
  (`build.py::caminho_por_token`): token `LP/PAGINA/LANDING/C1` ou `FORM/FORMULARIO/DIRETO/TYPEFORM/C2` no nome
  da campanha/conjunto/anúncio ou nas UTMs; sem token, campanha com Page Views > 0 = Caminho 1 (inferido);
  senão "Não identificado" (custos "-").
- **Alertas de dados** (topo da Visão Geral, `renderAlerts`): leads pagos sem UTM, dias fechados com gasto e 0
  inscrições, faixa de faturamento não reconhecida.
- **Modo cliente** (botão ou `?cliente=1`): esconde `.tech` (lista de leads, alertas, aba Insights) e as notas.
- Metas padrão: `META_CPL = 70`, `META_CPMQL = 160` (hipótese: CAC R$ 700 com ~10% lead→venda).
- Datas dos gráficos em dd/mm (`ddmm`).
- **CRM do comercial** (`build.py::apply_crm`): planilha `1ML8qSJrjtwUfriAPWGG-DPI5RZnk3qJkV492lxYzSlo` gid `1516858908`
  ("CRM Imersão AYA - Controle"). Status → etapa por palavra-chave (`crm_stage`); cruza com leads por e-mail e,
  sem e-mail, telefone (`_ek/_pk`, removidos antes do HTML). **Observações nunca vão para a página.** Vendas =
  status "Vendido" (data de "Data da venda" se existir; senão conta no dia de hoje). Falha no CRM não derruba o build.
  UI: "Funil comercial" na aba Metas & Pacing (etapas, vendedores, MQLs não trabalhados) e coluna CRM na lista de leads.

- **Vendas de ingresso** (aba `vend`, `renderVend`): planilha `1td8Yro-6NIVYQNSbb7xhUQyMCKHuOGIPa5xLgpecU2U` gid `0`
  ("Controle de Alunos - Imersão AYA - 01"; cabeçalho na 2ª linha, achado por "Nome do Aluno"/"Data de Compra") →
  `build.py::apply_vendas` → `vendas_det[]` `{d,sd,v,canal,via,vl,camp,adset,ad,trk,nm,forma,origem,fileira,funil,ld,lsrc,lq,lfat}`.
  Atribuição: 1º UTM CAMPAIGN/UTM CONTENT da planilha (conjunto do lead casado ou, se o anúncio só roda em 1 conjunto
  daquela campanha, do Meta; senão "(conjunto não informado)"); 2º cadastro no formulário por e-mail → telefone → nome
  ("primeiro último", só se for 1 pessoa — `_ek/_pk/_nk`, removidos em `strip_join_keys`); 3º "sem atribuição".
  Venda sem data entra no `date_min`. **CPF, Entrada e Observações nunca vão para a página.** Quando a planilha carrega,
  ela é a fonte de `vendas` (Metas & Pacing); senão cai no CRM. KPIs: ingressos, receita, CAC/ROAS do tráfego
  (gasto Meta ÷ vendas com Canal = Tráfego), lead→venda, MQL→venda, dias do cadastro à compra; tabelas por canal,
  origem, atribuição, Campanha/Conjunto/Anúncio × vendas e lista de compradores (mascarada). Falha não derruba o build.
  **Vendas/Receita/ROAS/CAC também entram na agregação geral** (`emptyAgg` vd/rv, `addVenda`, `derive` roas/cac): 8ª etapa
  "Vendas" no funil (Visão Geral = todas as vendas; Meta Ads = só Canal = Tráfego, via `metaScope().fV`, que segue o
  filtro cruzado), colunas Vendas/ROAS na tabela diária e no compilado, e Vendas/Receita/ROAS/CAC nas tabelas hierárquicas.

- **Seguidores** (aba `seg`, `renderSeg`): aba "Seguidores" da planilha de Queries lida por nome (gviz,
  `build.py::build_followers`): `{d,camp,adset,ad,sp,im,cl,seg}`; `seg` vazio = não preenchido (fica fora do
  custo por seguidor, entra no gasto). Funil Gasto → Impressões → Cliques → Seguidores, diário, KPIs, anúncios e
  hierarquia com filtro cruzado próprio (`segSel`). **O gasto de seguidores entra no investimento da aba Metas &
  Pacing** (verba = captação + conteúdo); a aba Queries não tem mais a campanha E1-DIST (sem sobreposição — o
  build loga a checagem). Falha ao ler a aba não derruba o build.

**Regras das tabelas:** cabeçalho sticky; ordenação tri‑state; colunas redimensionáveis;
"Total Geral" fixo; **nenhum valor/dimensão truncado** (tabela fit ganha rolagem lateral se
faltar espaço — `fitColWidth`); seleção com toggle + Ctrl; filtro cruzado bidirecional.

`localStorage`: `dm_metas:<repo>` e `dm_colw:<repo>`; `dm_theme` é global.

## Rodar/testar local

```bash
python build/build.py --leads-file leads.csv --meta-file queries.csv --out dist/index.html
```

## Publicação — problemas conhecidos
1. **cron-job.org só funciona na `main`** (`workflow_dispatch` só existe na branch padrão).
2. **Pages** precisa estar em Settings → Pages → Source = **GitHub Actions**.
3. **Token exposto:** se um token foi colado no chat, **revogar e gerar um novo**.
