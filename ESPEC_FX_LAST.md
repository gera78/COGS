# COGS - FX sem saldo (último FX diferente de zero)

## Objetivo
Quando o material fica sem saldo intercompany, a coluna `FX` da `Y0000CO_COGS`
deixa de vir zerada e passa a trazer o **último FX diferente de zero** do
material/planta.

## Regra (`FORM FX_RESOLVE`, `Y0000CO_COGS_F01`)
A mesma regra vale para as linhas de item (`IT`), de período (`PT`) e de
carry-forward (`PT` de saldo, sem documento no período):

1. Se `ACUM_GR_IC` > 0,0001: `FX = ACUM_GR / ACUM_GR_IC` (como antes).
2. Se `ACUM_GR_IC` for zero, negativo ou residual (≤ 0,0001), ou se a divisão
   der zero: `FX` = último FX diferente de zero do material/planta
   (`GV_LAST_FX`).
3. Material que nunca teve FX diferente de zero: `FX` = 0.

Antes da mudança o item usava "`ACUM_GR_IC` diferente de zero" e o período
"`ACUM_GR_IC` > 0,0001"; agora os dois usam a regra do período. A linha de
carry-forward não tinha FX (ficava sempre 0); agora segue a regra acima.

## Como o último FX é guardado
- Dentro da execução: `GV_LAST_FX` (TOP), atualizado a cada FX calculado e
  limpo na troca de material/planta (`CLEAR_VAR_ACCUMULATED`).
- Entre períodos (modo delta): campo `LAST_FX` da `Y0000CO_COGS_BAL`, gravado
  no fechamento do período (`TY_PRECISION-LAST_FX`) e lido em
  `LOAD_OPENING_BALANCE`.

## Indicador `FX_CARRIED`
Nas linhas sem saldo IC, o `FX` **não fecha** com `AC_WRX / AC_WRX_IC` da
própria linha (que ficam 0 / 0 ou com `AC_WRX_IC` negativo): ele é o câmbio
herdado do último saldo. Essas linhas ficam com **`FX_CARRIED = 'X'`** na
`Y0000CO_COGS` (e na `Y0000CO_COGS_DEL`) e com a coluna **FX Carried** no ALV
e no Excel. Com FX calculado normalmente, ou sem FX anterior (FX = 0), o
campo fica em branco.

Nenhum cálculo de custo usa o `FX` (GR, GR_IC, ICP, PU_*, UNIT_*, AC_*, GI FX e
DOC_FX não mudam). Relatórios ou extrações fora do COGS que leem
`Y0000CO_COGS-FX` passam a receber o último FX em vez de 0.

## Validação (`Y0000CO_COGS_CHECK`)
- Regra 05 (`FX = AC_WRX / AC_WRX_IC`): só verificada com `AC_WRX_IC` > 0,0001
  (antes: valor absoluto) e `FX_CARRIED` em branco.
- Regra 09 (WE em moeda única, FX = 1): com `AC_WRX` e `AC_WRX_IC` zerados,
  espera 1 (FX herdado); espera 0 só se o material ainda não tem FX.

## Objetos

| Objeto | Alteração |
|---|---|
| `Y0000CO_COGS_BAL` | campo novo `LAST_FX` no fim da tabela, elemento `Y0000CO_FX` (o mesmo do `FX` da `Y0000CO_COGS`), referência `RHCUR` – **manual na SE11** |
| `Y0000CO_COGS` / `Y0000CO_COGS_DEL` | campo novo `FX_CARRIED` no fim da tabela, elemento novo `Y0000CO_FX_CARRIED` (domínio `XFELD`) – **manual na SE11** |
| `Y0000CO_COGS_TOP` | `GV_LAST_FX`, `GV_FX_CARRIED`, `TY_OUT-FX_CARRIED` e `TY_PRECISION-LAST_FX` |
| `Y0000CO_COGS_F01` | `FORM FX_RESOLVE` (devolve FX e indicador); uso em `CALC`, `FILL_OUT_ITEM`, `FILL_OUT_PERIOD`, `APPEND_CARRYFORWARD_LINE`; `LAST_FX` em `LOAD_OPENING_BALANCE`, `GT_PRECISION` e `CLEAR_VAR_ACCUMULATED` |
| `Y0000CO_COGS_ALV` | coluna `FX Carried` (ALV e exportação) |
| `Y0000CO_COGS_CHECK` | regras 05 e 09 |

## Ativação
1. SE11: `Y0000CO_COGS_BAL` → incluir `LAST_FX` / `Y0000CO_FX` no fim, ativar
   (se pedir ajuste de banco, SE14 "Ativar e ajustar banco", mantendo dados).
2. SE11: elemento de dados `Y0000CO_FX_CARRIED` (domínio `XFELD`, textos
   "FX Carried" / "FX carried from last balance"); incluir `FX_CARRIED` no fim
   da `Y0000CO_COGS` e da `Y0000CO_COGS_DEL`; ativar (SE14 se pedir).
3. `Y0000CO_COGS_TOP`, depois `Y0000CO_COGS_F01` e `Y0000CO_COGS_ALV`;
   verificar sintaxe de `Y0000CO_COGS` e `Y0000CO_COGS_ADMIN`.
4. `Y0000CO_COGS_CHECK`.
5. Reprocessar os períodos que devem mostrar o FX herdado. Os saldos já
   gravados na `Y0000CO_COGS_BAL` ficam com `LAST_FX` = 0 até o período ser
   regravado; o primeiro período reprocessado em modo delta parte de 0 quando
   o saldo anterior já estava zerado.
