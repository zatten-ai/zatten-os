# Agenda do CRM pelo MCP

Uma agenda por tipo de compromisso ("Visita", "Exame"). A doc do produto é
`/produto/agenda`; aqui estão o formato e o que costuma dar errado.

## O que dá para fazer

| Pedido | Como |
|---|---|
| Ver agendas, horários, bloqueios e lembretes | `get_template` → `agenda_types` |
| Criar uma agenda | `update_template` → `agenda_types` com um `name` novo |
| Mudar dias e horários, fuso, duração, vagas, antecedência, descrição, cor | `update_template` → `agenda_types` |
| Ativar ou desativar | `update_template` → `is_active` |
| Criar, trocar ou tirar lembretes | `update_template` → `reminders` |
| Criar o template do lembrete | `update_template` → `meta_templates` **ou** `zapster_templates` (regra 19) |
| Bloquear ou liberar dias e períodos, em várias agendas de uma vez | `update_agenda` → `block`, `unblock` |
| Renomear uma agenda | `update_agenda` → `new_name` |
| Dar a agenda ao agente | `update_template` → `langchain`, com as ações `agenda.*` e uma skill |
| Levar as agendas para outro projeto | `create_project` duplicando (os bloqueios vão junto; os eventos, não) |

**Não dá pelo MCP:** ver, marcar, remarcar ou apagar eventos, e apagar uma agenda. É no
painel, em **Agenda** (`/crm/agenda`).

## Criar

```json
{
  "agenda_types": [
    {
      "name": "Visita",
      "description": "Primeira visita de quem ainda não é cliente",
      "timezone": "America/Sao_Paulo",
      "slot_minutes": 40,
      "capacity": 1,
      "min_notice_slots": 1,
      "days": {
        "monday": [{ "start": "09:00", "end": "12:00" }, { "start": "13:00", "end": "18:00" }]
      },
      "reminders": [
        { "template_name": "lembrete_visita", "language_code": "pt_BR", "amount": 1, "unit": "days", "time": "09:00" },
        { "template_name": "lembrete_visita", "language_code": "pt_BR", "amount": 2, "unit": "hours" }
      ]
    }
  ]
}
```

Antes do "sim", pergunte o que não souber: dias e horários (com o almoço), duração,
quantas pessoas por horário, antecedência mínima e feriados.

- `slot_minutes`: 10, 15, 20, 30, 40, 45, 60, 90 ou 120.
- `min_notice_slots` é em **horários**, não em minutos: com 40 minutos, `2` = 80 minutos.
- `days`: dia ausente = **fechado**. `days`, `blocked_dates` e `reminders` valem por
  inteiro; campo ausente não mexe.
- Nasce **ativa**. Se o agente do projeto já tem as ações da agenda, ele passa a
  oferecê-la. Para revisar antes, crie com `is_active: false`.
- `description` é o que o agente lê para escolher entre as agendas. Capriche.

## Bloquear dias

```json
{
  "project_id": "…",
  "project_name": "…",
  "agendas": ["Visita", "Exame"],
  "block": [{ "from": "2027-01-10", "to": "2027-02-28" }]
}
```

Datas `AAAA-MM-DD`, as duas pontas contam; sem `to`, um dia só; até dois anos por
período. Inauguração: bloqueie de hoje até a véspera, em todas as agendas.

## Lembretes

1. A agenda cria as variáveis `agendamento_<slug>_data` e `agendamento_<slug>_hora` no
   contato. O `slug` vem no `get_template` e não muda ao renomear.
2. Crie o template com elas: `{{agendamento_visita_data}}` (05/01/2027) e
   `{{agendamento_visita_hora}}` (09:00). No oficial, espere `APPROVED`.
3. Ponha o template em `reminders`: até 5 por agenda. `unit: "days"` exige `time`;
   `amount: 0` com `days` é "no próprio dia". Limites: 1440 minutos, 720 horas, 60 dias.

A Zatten refaz os envios quando o evento muda e cancela quando ele é apagado. Mudar
`reminders` refaz os eventos futuros já marcados, até 40 por escrita; se sobrar, a nota
pede para a pessoa abrir a agenda no painel e salvar.

Não mande essas variáveis em `properties`: a agenda é quem as cria e preenche.

## O agente

```json
{ "_zatten": { "template": "agenda.list" } }
{ "_zatten": { "template": "agenda.events" } }
{ "_zatten": { "template": "agenda.hours" } }
{ "_zatten": { "template": "agenda.create" } }
{ "_zatten": { "template": "agenda.update" } }
{ "_zatten": { "template": "agenda.delete" } }
```

Junte uma `skill` de agendamento com o roteiro: ver se já existe algo marcado, escolher a
agenda, oferecer 2 ou 3 horários que vieram da consulta, confirmar dia e hora, marcar, e
só dizer que marcou com `ok: true`. No painel, o pacote **Agendamento completo** traz as
seis ações e essa skill prontas.

- `agenda.hours` diz se cada agenda está aberta ou fechada **agora** e quando abre, pelos
  `days` e `blocked_dates`. Lotada = aberta; dia bloqueado = fechada. Na skill, peça para
  separar por agenda ("exames só até 12h, visitas até 18h") em vez de "está fechado".
- Agente que já tinha as ações da agenda não ganha `agenda.hours` sozinho: mande a ação e
  o trecho da skill no bloco `langchain`.
- O lead pode ter **um agendamento futuro por agenda**. Para mudar, `agenda.update`.
- `test_agent` marca **de verdade** (regra 15): peça para apagar o evento de teste no painel.
- Não some com `schedule.add` para lembrar do evento: o lead receberia dois avisos.
