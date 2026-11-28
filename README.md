# Repertório: Teologia

Curso livre e gratuito de teologia em português do Brasil, do nível básico ao especialista (equivalente a bacharelado → mestrado), com 4 trilhas (Bíblia, Teologia sistemática, História da Igreja, Teologia prática), 96 aulas, 16 seminários, glossário, autores e obras, linha do tempo e guia da dissertação final.

Abordagem acadêmica e ecumênica: apresenta com equidade as tradições católica, ortodoxa e protestantes (luterana, reformada, anglicana, batista, metodista, pentecostal), separando fato histórico, consenso acadêmico, doutrina de cada tradição e interpretação.

## Conteúdo do pacote

| Arquivo | Para que serve |
|---|---|
| `index.html` | O curso inteiro (HTML + CSS + JavaScript, sem dependências externas) |
| `sw.js` | Service worker: deixa o curso disponível offline depois da primeira visita |
| `manifest.webmanifest` | Manifesto do PWA (nome, cores, ícones) — permite “instalar” o curso no celular ou no computador |
| `icons/` | Ícones PNG (192 e 512 px, normais e “maskable”) |
| `.nojekyll` | Diz ao GitHub Pages para servir os arquivos como estão |

## Publicar no GitHub Pages (5 minutos)

1. Crie um repositório novo no GitHub (por exemplo, `repertorio-teologia`), público.
2. Envie **todos os arquivos deste zip para a raiz do repositório**, mantendo a pasta `icons/`. Pelo site: *Add file → Upload files*, arraste os arquivos e a pasta, e clique em *Commit changes*. (O arquivo `.nojekyll` começa com ponto e pode ficar oculto no seu computador; se não conseguir enviá-lo, tudo funciona igual.)
3. Vá em *Settings → Pages*. Em *Build and deployment*, escolha *Source: Deploy from a branch*, branch `main`, pasta `/ (root)`, e clique em *Save*.
4. Em um ou dois minutos o endereço aparecerá no topo da página: `https://SEU-USUARIO.github.io/repertorio-teologia/`.

## Instalar como aplicativo (PWA)

- **Android (Chrome)**: abra o endereço, toque no menu ⋮ → *Instalar app* (ou *Adicionar à tela inicial*).
- **iPhone/iPad (Safari)**: abra o endereço, toque em *Compartilhar* → *Adicionar à Tela de Início*.
- **Computador (Chrome/Edge)**: clique no ícone de instalação na barra de endereço.

Depois da primeira visita, o curso funciona sem internet. Os vídeos (links de busca no YouTube) e as leituras externas, naturalmente, precisam de conexão.

## Progresso e privacidade

O progresso (aulas concluídas, última aula, anotações, tema claro/escuro) fica salvo **apenas no seu navegador** (localStorage). Nada é enviado a servidor algum. O botão “Apagar meu progresso”, na página *Como usar o curso*, apaga tudo.

## Atualizar o curso

Substitua os arquivos no repositório pelos de uma nova versão. O `sw.js` tem um número de versão no nome do cache; ao mudar, os aparelhos baixam a versão nova na visita seguinte (às vezes é preciso fechar e abrir o app duas vezes).

## Abrir sem GitHub

Basta abrir `index.html` no navegador. Tudo funciona, exceto a instalação como app e o modo offline, que exigem um endereço `https://`.

## Licença e fontes

Textos do curso: uso livre para estudo. Citações longas são apenas de obras em domínio público; citações de obras protegidas são breves, com fonte. Os links “Assista à aula” são **buscas** no YouTube, não vídeos específicos — escolha as aulas de instituições e professores reconhecidos.
