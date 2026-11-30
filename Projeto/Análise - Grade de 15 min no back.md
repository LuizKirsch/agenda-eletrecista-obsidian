---
tags: [analise]
data: 2026-11-24
---
# Análise: grade de 15 min no back

Origem: item "Grade de 15 minutos só no front" do [[Status da Implementação]] ([[P1.1 - Arrastar atividade#RN 7|RN 7]]).

## O que as regras dizem
- [[P1.1 - Arrastar atividade#RN 7|RN 7]] e [[RF 1.9]] falam só do **arraste**: o horário em que a atividade é solta encaixa em 15 min.
- [[P4.2 - Aceitar ou recusar orçamento#RN 67|RN 67]]: a **recomendação** sugere horários na grade, mas o usuário pode ajustar data e início de cada atividade.
- [[RF 6.5]]: uma nova atividade da OS começa no fim da anterior. [[RF 6.10]] e [[P6.2 - Remarcar OS inteira#RN 6|RN 6]]: ao remarcar a OS inteira, as atividades ficam encadeadas, sem intervalos.
- A duração (tipo de atividade e item do orçamento) é um inteiro de 5 a 720 minutos, de 1 em 1 minuto. Quando a duração não é múltipla de 15, o RF 6.5 e o RF 6.10 geram inícios fora da grade de propósito.
- Nenhuma regra exige a grade na digitação manual (formulário da OS, remarcar atividade, aceite).

## Campos de hora recebidos pelo back

| Rota / campo | Origem no front | Grade? | Mensagem 400 |
|---|---|---|---|
| `POST/PUT /os`: `atividades[].hora_inicio` (`lerHorario`) | OsForm, digitação livre + RF 6.5 | **Não** | `Preencha o campo Início{sufixo}.` |
| `POST/PUT /os`, `PATCH /atividades-os/:id/horario`: `hora_fim` | calculado (início + duração) | **Não** | `Preencha o campo Fim{sufixo}.` |
| `PATCH /atividades-os/:id/horario`: `hora_inicio` (`lerHorario`) | arraste "só esta" (na grade) **e** formulário Remarcar (livre) | **Não** (pendência 2) | `Preencha o campo Início.` |
| `POST /os/:id/deslocar`: `hora_inicio` | só o arraste (RN 7) | **Sim**, depois de corrigir `Grade.jsx:154` | `O campo Início deve estar em intervalos de 15 min (00, 15, 30 ou 45).` |
| `POST /orcamentos/:id/recomendar`: `hora_inicio` | campo livre; o algoritmo já arredonda com `teto15` | **Não** | `Preencha o campo Início.` |
| `recomendar`: `atividades[].hora_inicio` (fixas) | horários que o usuário pode ter ajustado (RN 67) | **Não** | `Preencha o campo Início ({n}º item).` |
| `POST /orcamentos/:id/aceitar`: `atividades[].hora_inicio` | recomendação ou ajuste manual (RN 67) | **Não** | `Preencha o campo Início ({n}º item).` |

O back não tem rotas de expediente ou bloqueio. As demais horas são calculadas no back e não chegam como entrada: o encadeamento do `deslocar`, o `hora_fim` do aceite e as sugestões da recomendação, que já ficam na grade.

## Riscos da validação feita em 24/11 (`ehHora` com grade em todo início)
1. **Criar OS:** com um tipo de 40 min, a 2ª linha começa às 08:40 por causa do RF 6.5, e o salvamento devolve 400.
2. **Editar OS:** o `PUT /os` reenvia todas as atividades, inclusive as concluídas ou canceladas, que não podem ser editadas. Se alguma tem início fora da grade, por dado legado ou pelo encadeamento do RF 6.10, a OS nunca mais pode ser salva.
3. **Arrastar um grupo:** `Grade.jsx:154` envia `grade + (início da referência − início do grupo)`. Se a 1ª atividade do grupo não está agendada e dura 40 min, o início vira 08:40, e o `deslocar` devolve 400.
4. **Remarcar e aceitar:** a digitação manual é recusada, e o campo `type="time"` não avisa nada antes do envio.

## Dados legados
É quase certo que existem. Desde o início, o RF 6.5, o RF 6.10 e os campos de hora livres gravam inícios fora da grade, e o banco não tem CHECK nos minutos. Para conferir no MySQL de produção:

```sql
SELECT COUNT(*) FROM atividade_os WHERE MINUTE(hora_inicio) % 15 <> 0 OR SECOND(hora_inicio) <> 0;
```

## Pendências (responsável: Luiz)
1. Confirmar que a RN 7 vale só para o arraste. Se a grade tiver de valer também na digitação, é uma regra nova, que entra em conflito com o RF 6.5 e o RF 6.10 e precisa de decisão.
2. O `PATCH /atividades-os/:id/horario` atende o arraste e o formulário. Para validar a grade só no arraste, seria preciso separar a origem, ou aceitar que o back não valida esse caso.
3. A RN 7 diz hoje que "a duração varia de 5 em 5 minutos". Isso está errado: o mínimo é 5, e o passo é 1 minuto. A frase sobre o back validar o início "na OS e no aceite" também precisa voltar, conforme a decisão da pendência 1.
