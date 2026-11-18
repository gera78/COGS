# COGS - Empresa (RCOMP)

## Objetivo
Gravar em cada linha da `Y0000CO_COGS` a empresa (`T001-RCOMP`). Para a 0218, a
empresa vem da organização de vendas da linha (`TVKO`).

## Objetos

| Objeto | Alteração |
|---|---|
| `Y0000CO_COGS` | campo novo `RCOMP` (`RCOMP_D`, CHAR 6) logo após `MATNR` (primeiro campo depois da chave) |
| `Y0000CO_COGS_DEL` | mesmo campo, no fim da tabela, para o backup de deleção manter o valor |
| `Y0000CO_COGS_TOP` | `RCOMP` em `TY_OUT` + caches `GT_RCOMP_TVKO` / `GT_RCOMP_T001` + range `GR_RCOMP_VKORG_BUKRS` |
| `Y0000CO_COGS_F01` | `FORM GET_RCOMP`, chamado no fim de `GET_AUX_DATA` (depois do `VKORG`) |
| `Y0000CO_COGS_F02` | `GET_RCOMP` também no caminho só de carry-forward |
| `Y0000CO_COGS_ALV` | coluna `Company` no ALV / Excel |
| `Y0000CO_COGS_RCOMP_DDIC` (novo) | programa auxiliar que cria o campo `RCOMP` nas duas tabelas |

## Regra (`GET_RCOMP`)
Para cada linha de `GT_OUT` com `RCOMP` vazio:

1. Empresa em `GR_RCOMP_VKORG_BUKRS` (hoje só 0218) **e** linha com `VKORG`
   preenchido: `TVKO` pelo `VKORG` → `BUKRS` da organização de vendas →
   `T001-RCOMP` desse `BUKRS`.
2. Demais casos (outras empresas, `VKORG` vazio, `VKORG` não encontrado na
   `TVKO`): `T001-RCOMP` do `BUKRS` da própria linha (regra padrão).

Linhas de total da 0218 (`TYPE` = `PT` e `PC`) ficam **sem** `RCOMP`: o
total junta itens de organizações de vendas diferentes, que podem ter `RCOMP`
diferentes. Nas demais empresas os totais seguem a regra 2.

O `VKORG` da linha vem da ordem de venda (`BSEG-VBEL2` → `VBAK-VKORG`),
preenchido em `GET_AUX_DATA`. Linhas de item sem ordem de venda seguem a
regra 2.

Na `Y0000CO_COGS` o `RCOMP` é gravado no formato original, sem zeros à
esquerda (`108`, não `000108`).

**Mudança de 18/11/2026:** a regra por tabela de Mapping (`Y0000CO_COGS_RCP`,
BUKRS + WERKS → RCOMP) foi abandonada. A tabela, a opção "Maintain RCOMP
Mapping" do `Y0000CO_COGS_ADMIN` e a tela de manutenção foram removidas do
código; a tabela deve ser apagada na SE11 depois que o código novo estiver
ativo.

## Implantação
1. Criar o campo `RCOMP` nas tabelas: rodar `Y0000CO_COGS_RCOMP_DDIC` em DEV
   (primeiro com `P_TEST`), ou criar manualmente na SE11.
2. Atualizar os includes `TOP`, `F01`, `F02`, `ALV`, `SCR_ADM` e o programa
   `Y0000CO_COGS_ADMIN`, e ativar os programas que os usam (`Y0000CO_COGS`,
   `Y0000CO_COGS_ADMIN`).

## Observações
- Linhas já gravadas na `Y0000CO_COGS` antes da mudança ficam com `RCOMP`
  vazio (ou com o valor da regra anterior) até o período ser reprocessado.
- `TVKO` e `T001` são lidas uma vez por chave em cada execução (cache em
  memória).
