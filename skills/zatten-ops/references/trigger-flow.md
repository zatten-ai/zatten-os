# Trigger Flow pelo MCP: blocos e armadilhas

Use ao montar ou editar um fluxo (`flows` do `update_template`). A doc
(`/produto/trigger-flow/blocos`) tem o catálogo completo com exemplos; aqui fica
o formato do `config` dos blocos que mais confundem e o que já deu errado.

## O formato de um nó

```json
{ "id": "n2", "kind": "action", "type": "lead.add_tag", "config": { "tag_id": "VIP" }, "position": { "x": 0, "y": 168 } }
```

- `kind`: `trigger` (exatamente um por fluxo), `condition`, `action` ou `http`.
- `type`: o id do bloco. Gatilho só em `kind: "trigger"`; ação em `action`/`http`;
  condição não tem `type`. Id que não existe é recusado.
- `config`: os nomes de campo do editor. **Select grava texto**: `"true"`, não `true`.
- `position` pode faltar: o servidor empilha os nós e a pessoa arruma no canvas.
- Tag, coluna e departamento vão pelo **nome**; propriedade pelo **slug**;
  template do WhatsApp pelo **nome**. O e-mail de um responsável não vem na
  leitura: mantenha o `id` do nó para preservá-lo.

## Gatilhos novos

| `type` | `config` | Observação |
|---|---|---|
| `lead.attendance_inactive` | `{ delay, delay_unit }` | Lead escreveu e ninguém respondeu no tempo. `delay_unit`: `MINUTES`, `HOURS` ou `DAYS`. |
| `lead.lead_inactive` | `{ delay, delay_unit }` | Mensagem enviada ao lead e ele não respondeu. Template e mensagem de automação não iniciam a contagem. |
| `lead.human_entered` | `{ channel? }` | Primeira mensagem de uma pessoa da equipe depois que a IA falou. `channel`: `crm`, `phone` ou vazio (qualquer). As seguintes não disparam; volta a disparar quando a IA atua de novo. |
| `lead.ai_toggled` | `{ enabled }` | **Obrigatório**: `"true"` (ligou) ou `"false"` (desligou). Não existe "os dois": são dois fluxos. Pausar conta como desligar; a pausa automática quando a equipe responde não dispara. |
| `lead.property_changed` | `{ property, value?, value_operator? }` | `property` = slug. Sem `value` = qualquer mudança. Operador pelo tipo da propriedade (tabela abaixo). Traz o valor novo e o anterior. |
| `lead.assignee_changed` | `{ department_id?, user_email?, include_entry_assignment? }` | `include_entry_assignment: "true"` dispara também na atribuição da entrada do lead (padrão `"false"`). |

### Operador do "Propriedade alterada"

| Tipo da propriedade | `value` | `value_operator` |
|---|---|---|
| ENUM / FLOAT_ENUM | uma opção da lista | `eq` |
| NUMBER (inclusive moeda) | número com ponto (`"1500.00"`) | `gt` (maior), `lt` (menor) ou `num_eq` (igual, compara como número) |
| TEXT | trecho | `contains` |

`eq` sem operador é o formato antigo: compara texto exato. Em NUMBER, use `num_eq`.

## Ações novas

| `type` | `config` | Observação |
|---|---|---|
| `logic.wait` | `{ delay, delay_unit }` | Pausa o fluxo. Máximo de 30 dias. |
| `message.schedule_template` | `{ template_name, delay, delay_unit, time? }` | Agenda um template aprovado. `time` (`HH:mm`, horário de Brasília) só com `DAYS`. Fica nas mensagens agendadas do lead. |
| `ai.generate_text` | `{ prompt, include_history?, history_limit?, use_persona? }` | Gera texto sem ferramentas e **não envia nada**. Use `{{node.<id>.response.body.text}}` num "Enviar texto" depois. `history_limit` de 1 a 50 (padrão 20). **Só roda em agente LangChain**: fora dele a execução falha nesse passo (o `update_template` avisa em `notes`). |
| `lead.set_assignee` | `{ department_id, user_email? }` | Sem `user_email` = rodízio do departamento, **pulando o responsável atual**. |

## Armadilhas

- **Fluxo nasce desligado.** Ligar (`status: "ACTIVE"`) é pergunta à parte.
- **Uma execução ativa por fluxo e lead.** Um disparo novo substitui a execução
  que estava rodando (ela aparece como "Cancelada: substituída por novo disparo").
- **Ação que re-dispara o próprio gatilho vai por último no ramo.** Ex.: "IA
  ligada/desligada" com um "Ligar/desligar IA", ou "Responsável alterado" com um
  "Definir responsável". O disparo novo cancela a execução atual, e o que vier
  depois dela não roda.
- **Config inválida = o fluxo não é gravado.** Criar e editar passam pelas mesmas
  travas do canvas; o motivo vem em `notes`, com o id do nó.
- **"Gerar resposta com IA" em projeto que não é LangChain** grava, mas falha em
  toda execução. Confira o motor do agente antes.
- **"Tentar novamente"** uma execução que falhou é só no painel (aba Execuções),
  até 5 vezes, e continua do passo que falhou: esse passo roda de novo.
