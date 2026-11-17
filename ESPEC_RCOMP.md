# COGS - Empresa (RCOMP) por BUKRS/WERKS

## Objetivo
Gravar em cada linha da `Y0000CO_COGS` a empresa (`T001-RCOMP`), com possibilidade
de substituir o valor por planta através de uma tabela de Mapping.

## Objetos

| Objeto | Alteração |
|---|---|
| `Y0000CO_COGS` | campo novo `RCOMP` (`RCOMP_D`, CHAR 6) logo após `MATNR` (primeiro campo depois da chave) |
| `Y0000CO_COGS_DEL` | mesmo campo, no fim da tabela, para o backup de deleção manter o valor |
| `Y0000CO_COGS_RCP` (nova) | Mapping: chave `MANDT`, `BUKRS`, `WERKS` -> `RCOMP` |
| `Y0000CO_COGS_TOP` | `RCOMP` em `TY_OUT` + caches `GT_RCOMP_MAP` / `GT_RCOMP_T001` |
| `Y0000CO_COGS_F01` | `FORM GET_RCOMP`, chamado em `GET_AUX_DATA` |
| `Y0000CO_COGS_F02` | `GET_RCOMP` também no caminho só de carry-forward; forms da manutenção do Mapping |
| `Y0000CO_COGS_ADMIN` / `_SCR_ADM` | radio novo `P_RCP` ("Maintain RCOMP Mapping") |
| `Y0000CO_COGS_ALV` | coluna `Company` no ALV / Excel |
| `Y0000CO_COGS_RCOMP_DDIC` (novo) | programa auxiliar que cria os objetos DDIC |

## Regra (`GET_RCOMP`)
Para cada linha de `GT_OUT` com `RCOMP` vazio:

1. Busca `Y0000CO_COGS_RCP` por `BUKRS` + `WERKS`. Encontrou (e `RCOMP` preenchido): usa esse valor.
2. Não encontrou: usa o `T001-RCOMP` original do `BUKRS`.

Exemplo de Mapping:

| BUKRS | WERKS | RCOMP |
|---|---|---|
| 0218 | 9060 | 108 |
| 0218 | 9200 | 44 |

Na tabela de Mapping o valor fica no formato interno (`000108`, conversão ALPHA
do `RCOMP_D`, mesmo formato da `T001`). Na `Y0000CO_COGS` o `RCOMP` é gravado no
formato original, sem zeros à esquerda (`108`), venha do Mapping ou da `T001`.

## Manutenção do Mapping (`Y0000CO_COGS_ADMIN`, radio `P_RCP`)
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
