# COGS - Empresa (RCOMP)

## Objetivo
Gravar em cada linha da `Y0000CO_COGS` a empresa (`T001-RCOMP`). Para a 0218, a
empresa vem da organização de vendas da linha (`TVKO`).

## Objetos

| Objeto | Alteração |
|---|---|
| `Y0000CO_COGS` | campo novo `RCOMP` (`RCOMP_D`, CHAR 6) logo após `MATNR` (primeiro campo depois da chave) |
| `Y0000CO_COGS_DEL` | mesmo campo, no fim da tabela, para o backup de deleção manter o valor |
| `Y0000CO_COGS_RCP` (nova) | Mapping: chave `MANDT`, `BUKRS`, `WERKS` -> `RCOMP` |
| `Y0000CO_COGS_TOP` | `RCOMP` em `TY_OUT` + caches `GT_RCOMP_TVKO` / `GT_RCOMP_T001` + range `GR_RCOMP_VKORG_BUKRS` |
| `Y0000CO_COGS_F01` | `FORM GET_RCOMP`, chamado no fim de `GET_AUX_DATA` (depois do `VKORG`) |
| `Y0000CO_COGS_F02` | `GET_RCOMP` também no caminho só de carry-forward; forms da manutenção do Mapping |
| `Y0000CO_COGS_ADMIN` / `_SCR_ADM` | radio novo `P_RCP` ("Maintain RCOMP Mapping") |
| `Y0000CO_COGS_ALV` | coluna `Company` no ALV / Excel |
| `Y0000CO_COGS_RCOMP_DDIC` (novo) | programa auxiliar que cria os objetos DDIC |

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

**Mudança de 18/11/2026:** a tabela de Mapping `Y0000CO_COGS_RCP`
(BUKRS + WERKS → RCOMP) deixou de ser usada no cálculo. A opção de
manutenção no `Y0000CO_COGS_ADMIN` continua no código, mas não tem mais efeito
na COGS.

## Manutenção do Mapping (`Y0000CO_COGS_ADMIN`, radio `P_RCP`) - sem uso desde 18/11/2026
- Abre a tela 9100 (tela de seleção definida no `SCR_ADM`) com um
  `CL_GUI_ALV_GRID` editável acoplado, mostrando a tabela inteira (não usa
  período/BUKRS/WERKS da tela de seleção).
- Incluir / eliminar / copiar linha: botões da barra do próprio grid. Alterar:
  digitar na célula. Gravar: botão **Save** da barra do grid ou Executar (F8).
- Voltar / Sair / Cancelar com alterações não gravadas pergunta antes de sair.
- Validações ao gravar: os três campos obrigatórios; `BUKRS` existe na `T001`;
  `WERKS` existe na `T001W` e pertence ao `BUKRS` (`T001K`); `RCOMP` existe na
  `T880`; `BUKRS` + `WERKS` sem repetição.
- Acesso controlado pelo próprio `Y0000CO_COGS_ADMIN` (sem verificação de
  autorização de tabela). Com a tabela bloqueada por outro usuário, abre só
  para exibição e a tela informa quem está com o bloqueio.
- Nada criado à mão: sem dynpro, status GUI ou texto de seleção (o texto do
  radio é atribuído no `INITIALIZATION`).

## Implantação
1. Criar/ativar os objetos DDIC: rodar `Y0000CO_COGS_RCOMP_DDIC` em DEV
   (primeiro com `P_TEST`), ou criar manualmente na SE11.
2. Atualizar os includes `TOP`, `F01`, `F02`, `ALV`, `SCR_ADM` e o programa
   `Y0000CO_COGS_ADMIN`, e ativar os programas que os usam (`Y0000CO_COGS`,
   `Y0000CO_COGS_ADMIN`).
3. Cadastrar o Mapping no `Y0000CO_COGS_ADMIN`, opção "Maintain RCOMP Mapping".

## Observações
- Linhas já gravadas na `Y0000CO_COGS` antes da mudança ficam com `RCOMP`
  vazio até o período ser reprocessado.
- O Mapping é lido uma vez por execução (cache em memória).
