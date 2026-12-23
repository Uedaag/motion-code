# Motion Code

Página do **Motion Code** (Ueda Agency). Desde 23/12/2026 ela vende o curso de R$ 37 (curso Vídeo Motion com IA, guia e skill de bônus) pela Kiwify. A Comunidade aparece como segunda opção.

- Link de compra: `KIWIFY_CURSO`, no script do fim do `index.html`. Vazio = os botões só descem até o preço, então não publicar vazio.
- Preço: procurar `R$ 37` no `index.html` e `PRECO` no script. O valor da Comunidade (R$ 350) aparece em `.mais`.
- Vídeos: `assets/v/nome-loop.mp4` é o trecho curto e mudo; `assets/v/nome.mp4` é o inteiro, com som.
- `/pagamento` redireciona para `/#entrar` (em `vercel.json`).
- Para uma turma ao vivo nova, a página antiga com lotes e PIX está no commit `397c6c6`.

## Workshop ao vivo (29/10 e 26/11/2026)

A venda por lote e PIX foi encerrada. As funções abaixo continuam no ar para quem já comprou.

- `index.html`: página completa (HTML, CSS e JS sem build)
- `obrigado.html`: página depois do PIX, com o grupo do WhatsApp e o acesso aos bônus comprados
- `api/checkout.js`: cria a cobrança PIX na Abacate Pay com o lote do dia e os order bumps
- `api/entrega.js`: confere o pedido na Abacate Pay e libera os links dos order bumps pagos
- `entrega/`: páginas privadas dos order bumps (aula gravada, biblioteca de moldes, mesa de estilos)
- `assets/`: logo, favicon, foto, personagem e vídeos
- `vercel.json`: cache longo para `assets/` e `noindex` para `entrega/`

Variável de ambiente na Vercel: `ABACATEPAY_API_KEY` (precisa das permissões de produto e de checkout, incluindo `CHECKOUT:READ`).

Preços e order bumps ficam em `api/checkout.js` (o servidor decide o preço) e os valores mostrados na janela de compra ficam no objeto `PRECO` do `index.html`. Depois do evento, cole o link da gravação na variável `VIDEO` de `entrega/aula-tllu15yc57.html`.
