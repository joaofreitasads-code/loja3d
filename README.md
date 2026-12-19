# Central 3D – Loja de plataformas 3D

Site estático: importe este repositório na Vercel, sem configuração extra.

## Como adicionar ou mudar uma plataforma
No `index.html`, procure `const PRODUTOS = [` (no começo do script).
Cada plataforma tem: nome, categoria, preço, `checkout` (link de compra),
`pagina` (link da página de vendas, opcional), resumo, itens e imagens (pasta `img/`).
Sem `checkout`, o botão aparece como "Em breve".
