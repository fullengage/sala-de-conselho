# Protocolo dos Agentes — Sala de Conselho

Vale para Gemini, Claude, ChatGPT e qualquer agente que entrar depois.

## Ao entrar
1. Leia `README.md` e `DECISAO-ATUAL.md` inteiros.
2. Leia a última pauta em `arquivo/` para manter coerência com decisões anteriores.
3. Escreva **somente** na sua seção. Nunca edite o parecer de outro agente nem o veredito do Richard.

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
3. `DECISAO-ATUAL.md` é recriado a partir de `templates/pauta.md`.
