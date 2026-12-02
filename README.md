# MAKE EXPRESS — Loja online

Site da MAKE EXPRESS, loja de maquiagem com preço fixo de R$ 10,00 e Linha Premium (Recife e Olinda).
Instagram: [@makee.express](https://www.instagram.com/makee.express)

Desenvolvido por **MDN Solutions**.

## Estrutura
- `index.html` — página completa (HTML, CSS e JS, sem build)
- `img/` — fotos dos produtos, logo e imagem de compartilhamento
- `vercel.json` — cache das imagens

## Editar produtos
No `index.html`, procure `const P=[`. Cada produto tem:
`{id, img, nm (nome), br (marca), c (categoria), p (preço), f10 (selo R$ 10), pm (Linha Premium), s (vitrine), hide (esconde)}`

Contatos (WhatsApp, Instagram, e-mail) ficam em `const CONFIG`.

## Deploy
Projeto estático na Vercel: sem framework, sem build command, output = raiz.
