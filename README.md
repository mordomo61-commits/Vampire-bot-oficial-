# 🧛 Vampire Bot

Bot Discord completo com tickets, economia de moedas, minigames (Mines, Blackjack, CoinFlip), quiz, moderação, webhooks, link blocker, auto roles, reaction roles e muito mais.

---

## ⚡ Hospedagem — Passo a Passo

### 1. Pré-requisitos
- [Node.js 20+](https://nodejs.org/)
- [pnpm](https://pnpm.io/) ou npm
- Um banco de dados **PostgreSQL** (Railway, Supabase, Neon, ElephantSQL ou local)

### 2. Configurar variáveis de ambiente
```bash
cp .env.example .env
```
Edite o arquivo `.env` e preencha:
- `DISCORD_TOKEN` → Token do bot (Discord Developer Portal)
- `DISCORD_CLIENT_ID` → ID da aplicação  
- `DATABASE_URL` → URL de conexão PostgreSQL

### 3. Instalar dependências
```bash
npm install
```

### 4. Criar as tabelas no banco de dados
```bash
npx drizzle-kit push --config drizzle.config.ts
```

### 5. Registrar os slash commands no Discord
```bash
npx tsx src/deploy.ts
```
> Faça isso apenas uma vez (ou sempre que adicionar/remover comandos).

### 6. Iniciar o bot
```bash
# Produção
npx tsx src/index.ts

# Desenvolvimento (recarrega automaticamente)
npx tsx watch src/index.ts
```

---

## 📋 Comandos disponíveis

| Categoria | Comandos |
|-----------|---------|
| 🎫 Tickets | `/ticketpainel` |
| 💰 Economia | `/coins`, `/daily`, `/transferir`, `/pedir` |
| 🎮 Minigames | `/mines`, `/blackjack`, `/coinflip` |
| 🧠 Quiz | `/quiz` |
| 🛡️ Moderação | `/ban`, `/kick`, `/mute`, `/unmute`, `/clear`, `/warn` |
| 🎭 Cargos | `/reactionrole`, `/buttonrole`, `/autorole` |
| 🔗 Links | `/linkblock` |
| 📨 Embeds | `/embed` |
| 🪝 Webhooks | `/webhook` |
| 😀 Emoji/Sticker | `/emoji`, `/sticker` |
| ❓ Ajuda | `/ajuda` |

---

## 🗃️ Banco de Dados

O bot usa **PostgreSQL** com Drizzle ORM. As tabelas são criadas automaticamente com:
```bash
npx drizzle-kit push --config drizzle.config.ts
```

---

## 🔗 Links
- Servidor de suporte: https://discord.gg/pZ2YpmEDSG
- Link de convite: https://discord.com/oauth2/authorize?client_id=SEU_CLIENT_ID&permissions=8&scope=bot+applications.commands
