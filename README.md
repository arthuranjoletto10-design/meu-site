# Meu Site

Site de teste para praticar Git e GitHub. Cada versão é um commit com tag:

| Tag  | O que mudou |
|------|-------------|
| v1.0 | Página inicial básica |
| v2.0 | Estilo CSS |
| v3.0 | Menu de navegação e página Sobre |
| v4.0 | Botão interativo com JavaScript |
| v5.0 | Modo escuro automático e rodapé |

## Como subir para o GitHub

1. Crie um repositório vazio no GitHub (sem README).
2. Dentro desta pasta, rode:

```bash
git remote add origin https://github.com/SEU-USUARIO/meu-site.git
git push -u origin main --tags
```

## Comandos para testar

```bash
git log --oneline          # ver as 5 versões
git checkout v2.0          # voltar para a versão 2
git checkout main          # voltar para a versão atual
git diff v1.0 v5.0         # comparar a primeira com a última
```

## Publicar com GitHub Pages

No repositório: Settings → Pages → Source: "Deploy from a branch" → branch `main`, pasta `/ (root)`.
