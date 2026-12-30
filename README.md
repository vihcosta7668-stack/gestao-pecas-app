# Gestão de Peças

App de celular (PWA) para recebimento, conferência, estoque e entrega de peças.

## Publicação
GitHub: *Settings → Pages → Deploy from a branch → `main` / `(root)`*.
No plano gratuito do GitHub, o Pages exige repositório público.

## Instalar no celular
- Android (Chrome): abrir o link → menu ⋮ → *Instalar app* ou *Adicionar à tela inicial*.
- iPhone (Safari): abrir o link → *Compartilhar* → *Adicionar à Tela de Início*.

## Dados
Ficam somente no aparelho. Para passar para outro, use *Backup completo (JSON)* e *Importar backup* no menu.
Para começar o uso real, use *Zerar base* (o app abre com dados de demonstração).

Ao alterar arquivos, aumente `VERSAO` em `sw.js`.

`vendor/jsQR.js`: leitor de QR (jsQR 1.4.0, licença em `vendor/jsQR.LICENSE`).
