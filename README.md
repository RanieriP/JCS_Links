# JCS_Links

O endereço https do app Portal JCS TECH: **https://app.jcstech.com.br**.

- `.well-known/assetlinks.json`: o arquivo que o Android confere para abrir
  o app direto por um link https (Android App Links). Leva o pacote do app
  (`com.jcstech.portal`) e o SHA-256 da chave de assinatura do app
  no Google Play (Play Console › Integridade do app › Assinatura do app).
- `404.html` e `index.html` (iguais): a página de quando o link cai no
  navegador. No Android, no caminho do cartão, ela abre o app pelo
  `intent://` com o pacote e o endereço próprio do app
  (`portaljcstech://portaljcstech.com/...`), que não depende da verificação
  do link; se o navegador não deixar abrir sozinho, mostra o botão "Abrir no
  app". Sem o app, ou no PC e no iPhone, vai para o mesmo endereço no
  `portal.jcstech.com.br`.
- `.nojekyll`: sem ele o GitHub Pages não publica a pasta `.well-known`.
- `CNAME`: o subdomínio do GitHub Pages.

O QR do cartão de lote leva `https://app.jcstech.com.br/producao/cartao?codigo=XXXXXX`.
Por que existe: a câmera de alguns Android (o Samsung A07) lê o endereço
`portaljcstech://...` do QR antigo como texto, e o `portal.jcstech.com.br`
(hospedado pelo FlutterFlow) não serve o `assetlinks.json`.

Conferir depois de publicar:

```
curl -i https://app.jcstech.com.br/.well-known/assetlinks.json
https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://app.jcstech.com.br&relation=delegate_permission/common.handle_all_urls
```
