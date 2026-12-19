# Deploy VPS — Farmando Aura

Site estático em **https://livros.faruk.dev.br**.

**Guia completo do GitHub Actions (PAT, secrets, validação):** [`github-actions-deploy.md`](github-actions-deploy.md)

## Infra

| Item | Valor |
| --- | --- |
| VPS | `92.112.177.249` |
| Path na VPS | `/opt/farmando-aura` |
| Domínio | `livros.faruk.dev.br` |
| Servir | Caddy `file_server` → `/opt/farmando-aura/site/` |

Arquivos sensíveis (PAT, chave SSH): **`C:\repo\secrets\`** (gitignored) — **nunca commitar**. Ver [`github-actions-deploy.md`](github-actions-deploy.md).

## DNS (Registro.br)

```text
A  livros  92.112.177.249
```

## Deploy manual (VPS)

```bash
cd /opt/farmando-aura
git pull origin main
DOMAIN=livros.faruk.dev.br APP_DIR=/opt/farmando-aura sh scripts/deploy-vps.sh
```

## Deploy automático

Workflow: [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)  
Configuração de secrets: [`github-actions-deploy.md`](github-actions-deploy.md)

## Verificação

```bash
curl -sI https://livros.faruk.dev.br/
```

---

## Migracao para o Coolify (2026-12-19)

Este app agora roda no **Coolify** da VPS, atras do Caddy. Leia primeiro
`C:\repo\vps\docs\vps\coolify-migracao.md` e `coolify.md`.

- Deploy: painel https://coolify.faruk.dev.br, ou push no GitHub (webhook ja criado).
- O Caddy faz o HTTPS e aponta para a porta do app no Coolify.
- O deploy antigo por GitHub Actions (`deploy.yml` -> `/opt/...`) continua no repo
  apenas como rollback. Quando o novo estiver estavel, ele deve ser desativado.
