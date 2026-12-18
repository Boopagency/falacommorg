# Fala Comorg — link na bio

Página de links do [@falacomorg](https://www.instagram.com/falacomorg/), projeto de estudantes de Comunicação Organizacional da UTFPR Curitiba, feito na disciplina de Produção Multimídia. Não é o canal oficial do curso. É o endereço que vai na bio do Instagram: newsletter, notícias, o curso e os contatos num lugar só.

## Como é feita

Site estático, sem build e sem dependências: abra o `index.html` no navegador e ele funciona.

- `index.html`: o conteúdo e os links.
- `styles.css`: o visual (colagem com a boca em retícula do logo, roxo `#6B1B9A`, amarelo `#FFBF00`, Barlow e Barlow Condensed, como no site e nos posts).
- `assets/`: a boca recortada do logo, o logo, os ícones da aba e a imagem de prévia (`og.jpg`, 1200×630).
- `fonts/`: Barlow e Barlow Condensed hospedadas aqui mesmo (licença SIL OFL em `fonts/OFL.txt`).
- `vercel.json`: cabeçalhos de segurança para a Vercel.

## Trocar um link

Cada link é um `<li>` dentro de uma das seções do `index.html` (`Quer estudar aqui?`, `Acompanhe a gente`, `Já é da Comorg?`, `Fale com a gente`). Troque o `href`, o título (`<strong>`) e a descrição (`<small>`).

Os links do site e da newsletter levam `?utm_source=ig&utm_medium=social&utm_content=link_in_bio`, a mesma marcação que o Instagram punha nos links da bio. Assim as estatísticas do Wix e do Substack continuam mostrando que a visita veio do Instagram. Mantenha nos links novos.

## Publicar

Qualquer hospedagem de arquivos estáticos serve. Na Vercel: importe este repositório, sem framework e sem comando de build. Depois de ter o endereço definitivo, troque o `og:image` do `index.html` pela URL completa da imagem (`https://.../assets/og.jpg`) e coloque esse endereço na bio do Instagram.
