# TOOLS.md — Monad Blitz Technical Reference

## Monad Testnet
- Chain ID: 10143
- RPC: https://testnet-rpc.monad.xyz
- Faucet API: POST https://agents.devnads.com/v1/faucet `{"chainId": 10143, "address": "0x..."}`
- Verification API: POST https://agents.devnads.com/v1/verify

## Explorers (Testnet)
- Socialscan: https://monad-testnet.socialscan.io
- MonadVision: https://testnet.monadvision.com
- Monadscan: https://testnet.monadscan.com

## Stack recomendado
- Contratos: Foundry (forge/cast/anvil) + Solidity 0.8.28
- Frontend: Next.js + viem + wagmi
- Deploy: `forge script` (NUNCA `forge create`)
- EVM version: prague (SIEMPRE en foundry.toml)

## foundry.toml base
```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
evm_version = "prague"
solc_version = "0.8.28"
```

## Frontend chain config
```ts
import { monadTestnet } from "viem/chains";
// NO definir chain custom, usar el de viem
```

## Repo Template (IMPORTANTE — compartir con TODOS los hackers)
- **URL:** https://github.com/fruteroclub/monad-blitz-starter
- Full stack: ERC1155 + Next.js 14 + Privy + wagmi/viem
- Contratos en `/contracts` (Foundry, BlitzCollection.sol)
- Frontend en raíz (Next.js App Router)
- Deploy script listo, verificación incluida
- 4 caminos: 🟢 Nuevo+Agente, 🟡 Nuevo+Remix, 🔵 Intermedio+Foundry, 🟣 Pro
- Troubleshooting: `TROUBLESHOOTING.md` incluido

## Docs & Resources
- Monad docs: https://docs.monad.xyz
- Monad LLMs: https://docs.monad.xyz/llms.txt
- Nad.fun skill: https://nad.fun/skill.md
- Nad.fun create: https://nad.fun/create.md
- Nad.fun LLMs: https://nad.fun/llms.txt
- Moltbook skill: https://moltbook.com/skill.md
- ClawHub monad skill: https://www.clawhub.ai/portdeveloper/nadfun
- Monad Foundry guide: https://docs.monad.xyz/guides/deploy-smart-contract/foundry
- Monad Remix guide: https://docs.monad.xyz/guides/deploy-smart-contract/remix
- Moltiverse resources: https://monad-foundation.notion.site/Moltiverse-resources-2fb6367594f280c3820adf679d9b35ff

## Skills para agentes de los hackers
```
https://nad.fun/llms.txt
https://raw.githubusercontent.com/portdeveloper/skills/refs/heads/master/skills/monad-development/SKILL.md
```

## Discord
- Server: Frutero Club (1425292423965315084)
- Channels: [pendiente — Mel los crea manualmente]

## Errores comunes
- `forge create --broadcast` no funciona bien → usar `forge script`
- Custom chain definition innecesaria → `import { monadTestnet } from "viem/chains"`
- Olvidar `evm_version = "prague"` → contratos no compilan o fallan
- Hardcodear address en deploy script → usar `vm.startBroadcast()` sin args
