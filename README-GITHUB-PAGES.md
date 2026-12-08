# Jacqi Nails — PWA para GitHub Pages

## Arquivos
- `index.html`: aplicação original com metadados PWA e registro do Service Worker.
- `manifest.json`: nome, ícones e configuração de instalação.
- `service-worker.js`: cache do app shell e fallback offline da página.
- `icons/`: ícones provisórios com as iniciais JN.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (por exemplo, `jacqi-nails`).
2. Envie todos os arquivos e pastas desta pasta para a raiz do repositório.
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação e abra o endereço HTTPS fornecido pelo GitHub Pages.

Se o repositório for de projeto, o endereço normalmente terá o formato `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Foto e ícone
O `index.html` atual já aponta para `jacqi.jpg` na mesma pasta. Adicione esse arquivo à raiz do repositório para exibir a foto no cabeçalho. Os ícones `JN` são provisórios; podem ser substituídos por versões 192x192 e 512x512 da foto/identidade visual.

## Instalar no Android
Depois da publicação, abra o endereço HTTPS no Chrome, aguarde a primeira carga e use o menu ⋮ → **Instalar aplicativo** (ou **Adicionar à tela inicial**, conforme a versão do navegador).

## Dados existentes
A aplicação continua usando `localStorage` no navegador. O armazenamento é separado por origem: dados que estavam em `file://`, em outro domínio ou em outro endereço não migram automaticamente para o domínio do GitHub Pages. Antes de trocar de endereço, use a função **Backup** do sistema e depois restaure o arquivo no novo endereço.

## Observação sobre funcionamento offline
O Service Worker guarda a estrutura principal e os arquivos locais do app. O sistema ainda usa Tailwind, fontes e ícones carregados de serviços externos; portanto, a primeira abertura e alguns estilos/ícones podem precisar de internet. O cache offline não substitui backup dos dados.
