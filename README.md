# Garimpo Tech — página de links de afiliado

Landing page mobile-first com os produtos divulgados nos vídeos do
[@garimpotech19](https://www.instagram.com/garimpotech19): reviews de tech sem
enrolação, achados de setup que valem o preço.

É uma página estática de arquivo único: tudo (HTML, CSS e a imagem do mascote
embutida em base64) está no `index.html`. Sem build, sem dependências.

## Como atualizar os produtos

1. Abra o `index.html` e localize o bloco `<article class="card">` do produto.
2. Para **trocar um produto**: edite o emoji do `.icon`, o título no `<h2>`, o
   benefício no `<p class="benefit">` e o link de afiliado no `href` do botão.
3. Para **adicionar um produto**: copie um bloco `<article class="card">...</article>`
   inteiro, cole antes do `</div>` que fecha a página (logo antes do `<footer>`)
   e troque os textos e o link. Produto novo entra no topo da lista.
4. Para **remover**: apague o bloco `<article class="card">...</article>` dele.
5. Não coloque preço fixo na página — preço de Shopee muda toda hora. O botão
   "Ver preço na Shopee" leva direto pro valor do momento.
6. Mantenha os links **sem** `target="_blank"`: o navegador interno do
   Instagram pode bloquear a abertura em nova aba. Link na mesma janela sempre.
7. Salve, faça commit e push na branch `main`. O GitHub Pages republica sozinho
   em cerca de 1 minuto.

## Como ativar o GitHub Pages (só na primeira vez)

1. No repositório, vá em **Settings > Pages**.
2. Em **Build and deployment > Source**, escolha **Deploy from a branch**.
3. Em **Branch**, selecione `main` e a pasta `/ (root)`, e clique em **Save**.
4. Aguarde ~1 minuto. A página fica em
   `https://rafaelfkn444-gif.github.io/garimpo-tech/`.

Depois é só colocar esse endereço na bio do Instagram/TikTok.

## Aviso

Os links da página são de afiliado da Shopee, com aviso no rodapé da página,
como pede a plataforma. Não há dados pessoais além do @garimpotech19.
