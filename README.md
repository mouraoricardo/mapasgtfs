# carris-mapas

Três minisites estáticos servidos por um Worker com static assets:
`/zodiaco/`, `/portugal/`, `/freguesias/` e uma página de entrada em `/`.

1. Endereço configurado: https://mapas.loungeapex.pt (muda em `wrangler.jsonc` se quiseres outro).
2. `npx wrangler login` (só na primeira vez).
3. `npx wrangler deploy`

O domínio personalizado cria o registo DNS e o certificado sozinho.
