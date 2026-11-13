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
| `Y0000CO_COGS_F02` | `GET_RCOMP` também no caminho só de carry-forward; forms da manutenção do De/Para |
| `Y0000CO_COGS_ADMIN` / `_SCR_ADM` | radio novo `P_RCP` ("Maintain De/Para RCOMP") |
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

`RCOMP_D` tem conversão ALPHA: `108` é gravado como `000108`, mesmo formato da
`T001`.

## Manutenção do De/Para (`Y0000CO_COGS_ADMIN`, radio `P_RCP`)
- Abre um ALV editável com a tabela inteira (não usa período/BUKRS/WERKS da
  tela de seleção).
- Linhas são incluídas, alteradas e eliminadas pelos botões do próprio grid; o
  botão **Save** na barra do grid (e o Gravar standard) grava na
  `Y0000CO_COGS_RCP`.
- Validações ao gravar: os três campos obrigatórios; `BUKRS` existe na `T001`;
  `WERKS` existe na `T001W` e pertence ao `BUKRS` (`T001K`); `RCOMP` existe na
  `T880`; `BUKRS` + `WERKS` sem repetição.
- Acesso controlado pelo próprio `Y0000CO_COGS_ADMIN` (sem verificação de
  autorização de tabela). Com a tabela bloqueada por outro usuário, abre só
  para exibição e o título do grid informa quem está com o bloqueio.
- Não usa dynpro, status GUI nem texto de seleção criados à mão: tela é
  `REUSE_ALV_GRID_DISPLAY_LVC` com o status standard e o texto do radio é
  atribuído no `INITIALIZATION`.

Linhas lidas de volta da `Y0000CO_COGS` (períodos já salvos) mantêm o `RCOMP`
gravado; só linhas com o campo vazio são preenchidas.

## Implantação
1. Criar/ativar os objetos DDIC: rodar `Y0000CO_COGS_RCOMP_DDIC` em DEV
   (primeiro com `P_TEST`), ou criar manualmente na SE11.
2. Atualizar os includes `TOP`, `F01`, `F02`, `ALV`, `SCR_ADM` e o programa
   `Y0000CO_COGS_ADMIN`, e ativar os programas que os usam (`Y0000CO_COGS`,
   `Y0000CO_COGS_ADMIN`).
3. Cadastrar o De/Para no `Y0000CO_COGS_ADMIN`, opção "Maintain De/Para RCOMP".

## Observações
- Linhas já gravadas na `Y0000CO_COGS` antes da mudança ficam com `RCOMP`
  vazio até o período ser reprocessado.
- O De/Para é lido uma vez por execução (cache em memória).
