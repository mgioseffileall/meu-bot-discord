# GioBot

Bot de moderação, utilidade e diversão para Discord, feito com [discord.py](https://discordpy.readthedocs.io/).

## Comandos

**Moderação**
- `/kick @membro [motivo]` — expulsa um membro (confirmação por botão)
- `/ban @membro [motivo]` — bane um membro (confirmação por botão)
- `/mute @membro minutos [motivo]` — silencia um membro por um tempo (timeout)
- `/warn @membro motivo` — envia um aviso por DM
- `/unban id_do_usuario [motivo]` — remove o banimento de um usuário
- `/clear [quantidade]` — apaga mensagens do canal

**Utilidade**
- `/ping` — mostra a latência do bot
- `/userinfo [@membro]` — mostra informações de um membro
- `/serverinfo` — mostra informações do servidor
- `/avatar [@membro]` — mostra o avatar de um membro

**Diversão**
- `/dado [lados]` — rola um dado
- `/poll pergunta` — cria uma enquete de sim/não
- `/senha [tamanho]` — gera uma senha aleatória (resposta privada)

Todos os comandos também funcionam com o prefixo `$` (ex: `$hello`), com a limitação de que respostas privadas (`ephemeral`) só funcionam de verdade na versão `/`.

## Rodando localmente

```bash
pip install -r requirements.txt
```

Cria um arquivo `.env` na raiz com:

```
DISCORD_TOKEN=seu_token_aqui
```

E roda:

```bash
python3 bot.py
```

## Deploy

Hospedado na [Discloud](https://discloud.com), com deploy automático via GitHub Actions (`.github/workflows/deploy.yml`) a cada `push` na branch `main`. O token do bot fica cadastrado direto no painel da Discloud (aba Variáveis), nunca no repositório.
