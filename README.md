# start-kit

Ponto de partida da aula **dApp do zero na Stellar com agente + MCP Raven**. Construímos um cofrinho de crowdfunding em Soroban, com login por passkey e deploy via Caatinga.

Base: [stellar-template-sveltekit-passkeys](https://github.com/ElliotFriend/stellar-template-sveltekit-passkeys) (Apache-2.0), o mesmo usado no tutorial Guestbook da doc oficial. Licença mantida em `LICENSE`. README original em `docs/TEMPLATE-README.md`.

## O que tem aqui
- `contracts/crowdfunding`: contrato vazio (só `version()`) com teste que passa. É o que construímos na aula.
- `contracts/hello_world` + `packages/hello-world`: referência do template que já funciona ponta a ponta.
- `src/`: frontend SvelteKit com Smart Account Kit e a rota `/api/send` (proxy do relayer).
- `caatinga.config.ts`: deploy do `crowdfunding` na testnet via `ctg`.
- `.mcp.json`: servidor MCP do Raven. `AGENTS.md` / `CLAUDE.md`: regras para o agente.

## Instale ANTES da aula
1. Rust (rustup) + `rustup target add wasm32v1-none`
2. [Stellar CLI](https://developers.stellar.org/docs/tools/cli/install-cli)
3. Node 26 (ver `.nvmrc`; Node 22 roda com aviso) e pnpm
4. Claude Code (ou outro agente com MCP)
5. Navegador com suporte a passkey (Chrome/Safari/Edge atuais)

## Setup
```sh
git clone https://github.com/Nearx-Labs/start-kit && cd start-kit
pnpm install
cp .env.example .env     # preencha PRIVATE_RELAYER_API_KEY
stellar keys generate stroopy --network testnet --fund
cargo test --workspace
```
Chave do relayer (grátis, testnet): https://channels.openzeppelin.com/testnet/gen. Fica só no servidor.

## Conectar o Raven
```sh
claude mcp add --transport http raven https://raven.stellar.org/mcp
```
Abra o Claude Code na pasta, rode `/mcp`, faça o login OAuth no navegador e marque o checkbox dos termos. Teste: *"Use o Stellar Raven para achar a doc oficial do Stellar RPC sobre checar o status de uma transação e cite a fonte."*

## Deploy com Caatinga
```sh
npx ctg doctor
npx ctg build crowdfunding
npx ctg deploy crowdfunding --network testnet --source stroopy
```
Use sempre alias de identidade em `--source`, nunca chave secreta.

## Rodar o frontend
```sh
pnpm dev
```

## Problemas comuns
- Variáveis `PRIVATE_*` indefinidas: reinicie o `pnpm dev` após editar `.env`.
- Relayer 401/403: gere outra chave no link acima.
- Login não acha a carteira: outro navegador/perfil; o indexador precisa de alguns ledgers.
- `ctg doctor` reclama de `wasm32v1-none`: rode o `rustup target add` acima.
