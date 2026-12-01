# Discord Bot de Registro de Membros

Bot em Python que dá boas-vindas a novos membros de um servidor Discord e libera o acesso quando eles se registram pelo comando `/registrar`.

## Como funciona

1. Um novo membro entra no servidor.
2. O bot envia uma mensagem de boas-vindas no canal `registro`, explicando como se registrar.
3. O membro usa `/registrar Nick#123456`.
4. O bot valida o formato, troca o apelido do membro e dá o cargo `Membro`, que libera o acesso aos canais.

## Funcionalidades

- Mensagem de boas-vindas automática no canal `registro` quando alguém entra
- Comando de barra (slash command) `/registrar Nick#123456`
- Validação do formato do apelido
- Troca automática do apelido e atribuição do cargo `Membro`
- Respostas visíveis só para quem usou o comando
- Tratamento de erros: formato inválido, falta de permissão e cargo inexistente

## Tecnologias

- Python
- discord.py (slash commands)
- python-dotenv
- Railway (hospedagem)

## Estrutura

```text
discord-bot/
├── BotDiscordRegistro/
│   └── bot.py
├── railway.json
├── requirements.txt
└── README.md
```

## Como rodar

1. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

2. Crie um arquivo `.env` dentro da pasta `BotDiscordRegistro`:

   ```env
   DISCORD_TOKEN=seu_token
   GUILD_ID=id_do_servidor
   ```

   O token fica só no seu `.env`. Nunca envie esse arquivo para o GitHub (ele já está no `.gitignore`).

3. No [Discord Developer Portal](https://discord.com/developers/applications), ative o **Server Members Intent** do bot.
4. No servidor, crie o canal `registro` e o cargo `Membro`. O cargo do bot precisa ficar acima do cargo `Membro`, com permissão para gerenciar apelidos e cargos.
5. Execute:

   ```bash
   python BotDiscordRegistro/bot.py
   ```

## Hospedagem

O projeto tem um `railway.json` pronto para deploy no [Railway](https://railway.app). Cadastre `DISCORD_TOKEN` e `GUILD_ID` nas variáveis de ambiente do serviço.

## Possíveis melhorias

- Mensagens e nomes de canal e cargo configuráveis
- Registro (log) de quem se registrou
- Validação mais rígida do formato `Nick#123456`
