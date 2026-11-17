# COGS – FX de Goods Issue (empresa 0218)

Especificação e plano de implementação para aprovação. Nenhum código foi alterado ainda.

## 1. Regra de negócio

| Item | Definição |
|---|---|
| Escopo | `RBUKRS` em `gr_fx_bukrs` (= 0218) e `BLART` em `gr_fx_blart` (= WL). Ranges globais, fáceis de ampliar |
| GI_CURR | Moeda do país da **planta**: T001W-LAND1 → T005-WAERS. Uma moeda por planta, definitiva |
| MRATE | Taxa tipo **M**, da moeda do WRX_IC (**RKCUR**; RHCUR se vazio) para **GI_CURR**, na **BUDAT** da linha. Aceita se VALID_FROM ≤ 45 dias antes da BUDAT. Moedas iguais → taxa 1 |
| GI_MRATE | **WRX_IC** da mesma linha × MRATE (`gv_vl_gr_ic`, coluna AF da planilha) |
| GI_INVCURR | WRX_IC da linha |
| GI_MRATE_ACC | Σ GI_MRATE dos WL, desde 2023012 (`GC_GOLIVE_FLOOR`) |
| GI_INVCURR_ACC | Σ GI_INVCURR dos WL, desde 2023012 |
| GI_FX | GI_MRATE_ACC / GI_INVCURR_ACC; 0 se divisor = 0 |
| DOC_FX | HSL / WSL da linha; 0 se WSL = 0. Calculado em **todas as linhas de item**, de qualquer empresa e qualquer BLART |
| Sem taxa válida | Linha não acumula; campos de linha ficam vazios; registrada no log |
| Estorno de WL | Documento original (`ACDOCA-XREVERSED = 'X'`) acumula normalmente, com a taxa da sua BUDAT. Documento de estorno (`ACDOCA-XREVERSING = 'X'`) entra com sinal invertido usando a **taxa da BUDAT do original** (original = `BKPF-STBLG/STJAH` do estorno → `BKPF-BUDAT`). Original + estorno somam zero nos dois acumuladores, sem resíduo de câmbio, independente de caírem no mesmo período ou em execuções diferentes. Original não encontrado → taxa da BUDAT do próprio estorno + log. **Tratamento pendente de validação do chefe** |

Plantas com conversão efetiva hoje: 9020 (SEK), 9060 (PLN), 9170 (GBP). Demais plantas: GI_CURR = EUR, MRATE = 1.

### Onde os valores aparecem

| Linha | Campos preenchidos |
|---|---|
| WL da 0218 (TYPE `IT`) | GI_CURR, MRATE, GI_MRATE, GI_INVCURR, GI_MRATE_ACC, GI_INVCURR_ACC, GI_FX, DOC_FX |
| Demais linhas de item (TYPE `IT`), qualquer empresa e BLART | DOC_FX |
| PERIOD TOTAL (TYPE `PT`) das plantas da 0218 | GI_CURR, GI_MRATE_ACC, GI_INVCURR_ACC, GI_FX (lidos pelo BW). Campos existentes da PT não mudam e não há linhas novas |
| Demais linhas | Vazios |

### Onde os valores são gravados

| Tabela | O quê |
|---|---|
| Y0000CO_COGS | As 8 colunas novas (linhas WL e PT, conforme acima) |
| Y0000CO_COGS_DEL | As mesmas 8 colunas (backup, mesma estrutura via MOVE-CORRESPONDING) |
| Y0000CO_COGS_BAL | GI_CURR, GI_MRATE_ACC, GI_INVCURR_ACC (saldo para continuar no período seguinte) |

Fora do escopo / sem impacto: VAS, LAS (a regra só atua em WL); passada de rateio (`gv_avg = 'X'`) – a regra não roda; tipo X (vira I ao salvar); CKM3/CHECK/SCHED/AUTORUN (não leem os campos novos); linha `PC` (PERIOD CLOSING) sem alteração.

## 2. Objetos de dicionário (SE11)

Padrão seguido: os acumulados e o FX atuais (`AC_WRX_IC`, `FX`) são D34N sem domínio. Os campos novos seguem o mesmo padrão.

### 2.1 Elementos de dados novos (tipo predefinido D34N, sem domínio)

| Elemento de dados | Rótulo curto / médio / longo / título |
|---|---|
| Y0000CO_MRATE | M Rate / M Rate GI / M Rate Plant Curr / M Rate |
| Y0000CO_GI_MRATE | GI MRate / GI Conv. Plant Cur / GI Converted Plant Curr / GI Plant Curr |
| Y0000CO_GI_INVCURR | GI Orig. / GI Original Value / GI Original Value / GI Original |
| Y0000CO_GI_MRATE_ACC | Acum GI Cv / Acum GI Converted / Acum GI Converted Plant Curr / Acum GI Conv |
| Y0000CO_GI_INVCURR_ACC | Acum GI Or / Acum GI Original / Acum GI Original Value / Acum GI Orig |
| Y0000CO_GI_FX | GI FX / GI FX (M Rate Avg) / GI FX Weighted M Rate / GI FX |
| Y0000CO_DOC_FX | Doc FX / Document FX / Document FX HSL/WSL / Doc FX |
| Y0000CO_BAL_GI_MRATE_ACC | (mesmos textos de Y0000CO_GI_MRATE_ACC) |
| Y0000CO_BAL_GI_INVCURR_ACC | (mesmos textos de Y0000CO_GI_INVCURR_ACC) |

GI_CURR usa o elemento standard **WAERS** (CUKY 5) – não precisa elemento novo.

### 2.2 Y0000CO_COGS – campos novos (no fim da tabela)

| Campo | Elemento de dados | Tipo | Ref. moeda |
|---|---|---|---|
| GI_CURR | WAERS | CUKY 5 | – |
| MRATE | Y0000CO_MRATE | D34N | – |
| GI_MRATE | Y0000CO_GI_MRATE | D34N | Y0000CO_COGS-GI_CURR |
| GI_INVCURR | Y0000CO_GI_INVCURR | D34N | Y0000CO_COGS-RHCUR |
| GI_MRATE_ACC | Y0000CO_GI_MRATE_ACC | D34N | Y0000CO_COGS-GI_CURR |
| GI_INVCURR_ACC | Y0000CO_GI_INVCURR_ACC | D34N | Y0000CO_COGS-RHCUR |
| GI_FX | Y0000CO_GI_FX | D34N | – |
| DOC_FX | Y0000CO_DOC_FX | D34N | – |

### 2.3 Y0000CO_COGS_DEL – mesmos 8 campos, mesmos nomes

Referências de moeda apontando para `Y0000CO_COGS_DEL-GI_CURR` / `Y0000CO_COGS_DEL-RHCUR`.

### 2.4 Y0000CO_COGS_BAL – campos novos (no fim da tabela)

| Campo | Elemento de dados | Tipo | Ref. moeda |
|---|---|---|---|
| GI_CURR | WAERS | CUKY 5 | – |
| GI_MRATE_ACC | Y0000CO_BAL_GI_MRATE_ACC | D34N | Y0000CO_COGS_BAL-GI_CURR |
| GI_INVCURR_ACC | Y0000CO_BAL_GI_INVCURR_ACC | D34N | Y0000CO_COGS_BAL-RHCUR |

Campos adicionados no fim de tabelas transparentes: a ativação ajusta a tabela no banco (sem SE14 manual na maioria dos casos). Como ainda não há produção, não há dados a migrar.

## 3. Plano de alteração no código

### TOP (Y0000CO_COGS_TOP)

- `ty_out`: 8 campos novos (`gi_curr TYPE waers`, demais `TYPE ty_num`).
- `ty_precision`: `gi_curr`, `gi_mrate_acc`, `gi_invcurr_acc`.
- Globais:
  - `gr_fx_bukrs TYPE RANGE OF bukrs`, `gr_fx_blart TYPE RANGE OF blart` (preenchidos uma vez na primeira chamada: 0218 / WL).
  - `gc_fx_rate_max_age TYPE i VALUE 45`.
  - Estado por material: `gv_fx_active`, `gv_gi_curr`, `gv_gi_mrate_acc`, `gv_gi_invcurr_acc`.
  - Caches: planta → moeda (hashed), taxa por (de, para, data) (hashed).
  - `gv_xreversing` (copiado da ACDOCA, já selecionada hoje).
  - Log: tabela interna com as linhas sem taxa / estornos sem original.

### F01 (Y0000CO_COGS_F01)

| FORM | Alteração |
|---|---|
| **novo** `fx_init_material` | Chamado no início de `process_details`. Ativa a regra se empresa ∈ `gr_fx_bukrs`; define `gv_gi_curr` (saldo da BAL, se houver; senão T001W → T005) |
| **novo** `fx_get_plant_currency` | T001W-LAND1 → T005-WAERS, com cache por planta |
| **novo** `fx_get_rate` | `READ_EXCHANGE_RATE` tipo M, cache por (de, para, data), regra dos 45 dias, taxa 1 se moedas iguais |
| **novo** `fx_calc_item` | Chamado em `fill_out_item` antes do APPEND. Só se `gv_fx_active`, `gv_blart ∈ gr_fx_blart` e `gv_avg` inicial. Calcula MRATE, GI_MRATE, GI_INVCURR, atualiza acumulados (estorno: sinal + taxa do original), GI_FX e DOC_FX, e preenche `gs_out_item` |
| **novo** `fx_get_original_budat` | Para linha com `XREVERSING = 'X'`: BKPF do estorno → `STBLG/STJAH` → BKPF do original → `BUDAT` (cache por documento) |
| `set_variables_acdoca` | Copia `xreversing` para `gv_xreversing` |
| `clear_var_accumulated` | Limpa os acumulados de GI |
| `load_opening_balance` | Lê `gi_curr`, `gi_mrate_acc`, `gi_invcurr_acc` da BAL |
| `fill_out_period` | PT: preenche GI_CURR, os dois ACC e GI_FX; `ty_precision`: os três campos de saldo |
| `append_carryforward_line` | PT de período sem movimento: mesmos campos a partir do saldo carregado; `ty_precision` idem |

### F02 (Y0000CO_COGS_F02)

- `save_cogs_output`, `save_precision_balance`, backup para DEL: **sem alteração** – usam MOVE-CORRESPONDING, os campos novos passam automaticamente.
- Sem alteração no F02. O log de FX (linhas sem taxa, planta sem moeda, estorno sem original) fica em `GT_FX_LOG` e, em background, cada ocorrência vai para o job log (mensagem 00/398, uma por planta + documento + motivo).

### ALV (Y0000CO_COGS_ALV)

- Os dois blocos de catálogo (`set_col` e `add_fcat`): 8 colunas novas, após `FX`.

### Sem alteração

Y0000CO_COGS, Y0000CO_COGS_ADMIN (programas principais), SCR/SCR_ADM, SSO/SSO_ADM, CHECK, CKM3, SCHED, AUTORUN.

## 4. Testes propostos

1. Planta 9060, material `63122-01540-31`, períodos 2023012–2024001: comparar GI_MRATE, ACC e GI_FX com as colunas New da planilha (usando a taxa da BUDAT de cada linha).
2. Planta EUR (ex.: 9050): MRATE = 1, GI_FX = 1, nenhuma linha no log.
3. Execução em dois blocos (2023012–2024006 e depois 2024007–2024012 em modo delta) deve dar o mesmo GI_FX final que uma execução única 2023012–2024012 (valida o saldo na BAL).
4. Empresa fora de 0218 e documentos não-WL: campos novos vazios.
5. PT: campos existentes idênticos à versão atual (comparação antes/depois).

## 5. Pendências

- **Estorno de WL**: validar com o chefe se existe como WL e se o tratamento acima (taxa do original) é o desejado.
- **Referência do estorno**: confirmar com um exemplo real que, no BKPF do documento de **estorno**, `STBLG/STJAH` apontam para o documento **original** (o SAP preenche nos dois sentidos).
