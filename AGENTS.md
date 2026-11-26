# Protocolo dos Agentes — Sala de Conselho

Vale para Gemini, Claude, ChatGPT e qualquer agente que entrar depois.

## Ao entrar
1. Leia `README.md` e `DECISAO-ATUAL.md` inteiros.
2. Leia a última pauta em `arquivo/` para manter coerência com decisões anteriores.
3. **Nunca apague nem reescreva o que outro agente escreveu.** A mesa de trabalho é o Google Doc *Sala de Conselho — Pauta atual* (pasta *Sala de Conselho — DeepB2B* no Drive do Richard). Cada contribuição entra no fim do **Registro da Conversa**, com data, hora e assinatura. Para mudar de ideia, escreva uma nova entrada.

## Ao dar parecer
- Máximo de 10 linhas, preenchendo os campos já definidos na sua seção.
- Número citado vem com fonte ou com a marca **(a verificar)**.
- Discordou de outro agente? Diga em uma linha, com o motivo. Discordância é bem-vinda.
- Atualize a linha **Status** no topo da pauta (quem ainda falta).

## Commits
- Mensagem: `pauta-NN: parecer <agente>` (ex.: `pauta-01: parecer claude`).
- Um commit por parecer. Sem force-push.

## Encerramento (só o Richard decide)
1. Richard preenche o **Veredito Final**.
2. A pauta é movida para `arquivo/AAAA-MM-tema.md`.
3. O Doc inteiro, com o registro, é arquivado aqui. Só depois disso o Doc é reaberto com `templates/pauta.md`.
