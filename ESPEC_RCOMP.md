# COGS - Empresa (RCOMP) por BUKRS/WERKS

## Objetivo
Gravar em cada linha da `Y0000CO_COGS` a empresa (`T001-RCOMP`), com possibilidade
de substituir o valor por planta através de uma tabela De/Para.

## Objetos

| Objeto | Alteração |
|---|---|
| `Y0000CO_COGS` | campo novo `RCOMP` (`RCOMP_D`, CHAR 6) no fim da tabela |
| `Y0000CO_COGS_DEL` | mesmo campo, para o backup de deleção manter o valor |
| `Y0000CO_COGS_RCP` (nova) | De/Para: chave `MANDT`, `BUKRS`, `WERKS` -> `RCOMP` |
| `Y0000CO_COGS_TOP` | `RCOMP` em `TY_OUT` + caches `GT_RCOMP_MAP` / `GT_RCOMP_T001` |
| `Y0000CO_COGS_F01` | `FORM GET_RCOMP`, chamado em `GET_AUX_DATA` |
| `Y0000CO_COGS_F02` | `GET_RCOMP` também no caminho só de carry-forward |
| `Y0000CO_COGS_ALV` | coluna `Company` no ALV / Excel |
| `Y0000CO_COGS_RCOMP_DDIC` (novo) | programa auxiliar que cria os objetos DDIC |

## Regra (`GET_RCOMP`)
Para cada linha de `GT_OUT` com `RCOMP` vazio:

1. Busca `Y0000CO_COGS_RCP` por `BUKRS` + `WERKS`. Encontrou (e `RCOMP` preenchido): usa esse valor.
2. Não encontrou: usa o `T001-RCOMP` original do `BUKRS`.

Exemplo de De/Para:

| BUKRS | WERKS | RCOMP |
|---|---|---|
| 0218 | 9060 | 108 |
| 0218 | 9200 | 44 |

`RCOMP_D` tem conversão ALPHA: na SM30, `108` é gravado como `000108`, mesmo
formato da `T001`.

Linhas lidas de volta da `Y0000CO_COGS` (períodos já salvos) mantêm o `RCOMP`
gravado; só linhas com o campo vazio são preenchidas.

## Implantação
1. Criar/ativar os objetos DDIC: rodar `Y0000CO_COGS_RCOMP_DDIC` em DEV
   (primeiro com `P_TEST`), ou criar manualmente na SE11.
2. Gerar o diálogo de manutenção da `Y0000CO_COGS_RCP` (SE11 > Utilitários >
   Gerador de atualização de tabela) e cadastrar o De/Para na SM30.
3. Atualizar os includes `TOP`, `F01`, `F02`, `ALV` e ativar os programas que
   os usam (`Y0000CO_COGS`, `Y0000CO_COGS_ADMIN`).

## Observações
- Linhas já gravadas na `Y0000CO_COGS` antes da mudança ficam com `RCOMP`
  vazio até o período ser reprocessado.
- O De/Para é lido uma vez por execução (cache em memória).
