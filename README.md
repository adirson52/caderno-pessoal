# Caderno Pessoal

Um espaço pessoal com acesso por senha, histórico local e interface para computador e celular.

A página de entrada abre o conteúdo cifrado com uma senha de acesso. A senha e o conteúdo em texto aberto não são incluídos neste repositório. A cifra é processada no navegador usando Web Crypto. Isso não equivale a autenticação no servidor: senhas simples continuam suscetíveis a tentativas de adivinhação offline. Não é um cofre para dados sigilosos.

Histórico e acesso lembrado ficam no navegador do visitante. Não há conta de usuário ou sincronização automática. Use as opções de exportar e importar em Ajustes para transferir entre aparelhos. Bloquear o acesso remove a chave lembrada e preserva o histórico já salvo.

## Hospedagem

GitHub Pages, publicação pela branch `main`, pasta `/ (root)`. Arquivos: `index.html`, `.nojekyll` e este README. O conteúdo permanece cifrado no HTML publicado.

## Aprender o fluxo

1. Um repositório guarda versões dos arquivos.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, `main` e `/ (root)`.
3. O Pages transforma esses arquivos em um endereço HTTPS.
4. Um novo commit na branch publicada atualiza o site.
5. Para despublicar, use a opção correspondente em **Settings → Pages**.

Não envie a senha, o HTML original sem cifra, cópias de progresso ou arquivos privados para este repositório. A alteração da senha exige gerar novamente o arquivo cifrado; editar a tela de entrada não muda a chave de acesso.

Documentação: [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), [criar um site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).
