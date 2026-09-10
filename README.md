<p align="center">
  <img src="docs/banner.svg" alt="Commitlint Config banner" width="100%" />
</p>

<h1 align="center">commitlint-config</h1>

<p align="center">
  <strong>EN</strong> Conventional Commits via commitlint + husky example<br/>
  <strong>PT</strong> Conventional Commits via commitlint + exemplo husky
</p>

<p align="center">
  <a href="https://github.com/manansbdb/commitlint-config/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/topic-commitlint-000000?style=for-the-badge" alt="commitlint" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| Example **commitlint** config for Conventional Commits, with husky-ready deps. | Exemplo de config **commitlint** para Conventional Commits, com deps husky. |
| Copy config, install packages, hook `commit-msg`. | Copia a config, instala pacotes, liga o hook `commit-msg`. |

```mermaid
flowchart LR
  A["💬 git commit"] --> B["🪝 husky commit-msg"]
  B --> C["📏 commitlint"]
  C --> D["✅ Valid / ❌ Reject"]
  style A fill:#3b82f6,stroke:#1d4ed8,color:#fff
  style B fill:#111827,stroke:#000,color:#fff
  style C fill:#f59e0b,stroke:#b45309,color:#fff
  style D fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/commitlint-config.git
cd commitlint-config
```

### 2) Copy into your project / Copia

```bash
cp commitlint.config.cjs /path/to/your-project/
cd /path/to/your-project
npm install -D @commitlint/cli @commitlint/config-conventional husky
npx husky init
echo 'npx --no -- commitlint --edit "$1"' > .husky/commit-msg
chmod +x .husky/commit-msg
```

### Requirements / Requisitos

- Node.js 18+
- `git` + `npm`
- See also `usage.md`

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/commitlint-config.git
cd commitlint-config
npm install
echo "feat: demo" | npx commitlint
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `commitlint.config.cjs` | Conventional config |
| `usage.md` | Hook setup notes |
| `package.json` | Dev dependencies |
| `SUPPORT.md` | Donations / Doações |

---

## Project layout / Estrutura

```text
commitlint-config/
├── docs/banner.svg
├── commitlint.config.cjs
├── package.json
├── usage.md
├── SUPPORT.md
└── README.md
```

---

## Support / Apoio

Bitcoin donations welcome / Doações em Bitcoin bem-vindas:

```
bc1q0qfnlnxyum9u45stzxe0a7jnhtj4j0usfkqdjw
```

See [SUPPORT.md](./SUPPORT.md).

---

## License / Licença

[MIT](./LICENSE) © 2026 manansbdb
