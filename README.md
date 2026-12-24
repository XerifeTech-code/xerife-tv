<div align="center">

# 📺 Xerife TV

**TV ao vivo, filmes e séries a partir de listas IPTV abertas — organizado por categorias, no PC e no Android.**

[![Baixar para Windows](https://img.shields.io/badge/Windows-baixar-0ea5e9?style=for-the-badge&logo=windows)](https://github.com/XerifeTech-code/xerife-tv/releases/latest/download/XerifeTV-Instalador.exe)
[![Baixar para Android](https://img.shields.io/badge/Android-baixar%20APK-22c55e?style=for-the-badge&logo=android)](https://github.com/XerifeTech-code/xerife-tv/releases/latest/download/XerifeTV-Android.apk)
[![Versão](https://img.shields.io/github/v/release/XerifeTech-code/xerife-tv?style=for-the-badge&color=f59e0b)](https://github.com/XerifeTech-code/xerife-tv/releases/latest)

**Grátis e completo.** Os anúncios (só banners) são de patrocinadores e ajudam a manter o projeto.

</div>

---

## ✨ O que é

O Xerife TV junta, num só lugar, as listas IPTV **abertas e públicas** que existem na internet, limpa, organiza por categoria e mostra tudo com capinhas bonitas.

O diferencial: **ele procura as listas brasileiras sozinho** (GitHub e espelhos) e **testa os canais em segundo plano**. Assim ele não fica parado quando uma lista cai. Os canais que realmente funcionam aparecem **primeiro**.

| | |
|---|---|
| 🇧🇷 **Foco no Brasil** | TV aberta, notícias, esportes, filmes e séries, infantil, documentários, regionais e mais — 16 categorias, sempre na mesma ordem. |
| 🌎 **Aba Mundo** | Canais em 12 idiomas (inglês, espanhol, francês, italiano, alemão, árabe, russo, turco, chinês, hindi, coreano, japonês). Fica separada da TV brasileira. |
| ✅ **Funcionando primeiro** | Cada canal é testado (abre a lista e baixa o primeiro pedaço de vídeo). Os que funcionam vão para o topo, os incertos descem, os que caíram vão para o fim. |
| 🗓️ **Guia de programação** | O que está passando agora e o que vem depois, nos canais que têm essa informação. |
| 🎬 **Clássicos do cinema** | Filmes em domínio público, por gênero, com títulos em português. Continua de onde parou. |
| 📁 **Google Drive** | Cole o link de uma pasta sua, compartilhada por link: cada pasta vira uma categoria, com capas, temporadas e legendas. Dá para juntar várias, e um título repetido vira reserva automática do outro. O link fica só no seu aparelho. |
| 👨‍👩‍👧 **Modo criança** | Mostra só o conteúdo infantil e pede senha para sair. |
| 🔁 **Várias fontes por canal** | O mesmo canal em várias listas vira um só. Se uma fonte falha, o player troca para outra sozinho. |
| 🔄 **Atualização na tela** | Saiu versão nova? Aparece um aviso dentro do app, no PC e no Android. |
| 🎮 **Controle remoto** | Navegação por setas/OK, feita para TV Box e Android TV. Também funciona por toque e arrastando o dedo para trocar de canal. |

## 🖼️ Telas

### Windows

| Início | TV ao vivo |
|---|---|
| ![Início no PC](docs/img/pc-inicio.png) | ![TV ao vivo no PC](docs/img/pc-tv.png) |

**Guia de programação**

![Guia no PC](docs/img/pc-guia.png)

**Mundo (outros idiomas)**

![Mundo no PC](docs/img/pc-mundo.png)

### Android (tablet, TV Box, Android TV)

| Início | TV ao vivo |
|---|---|
| ![Início no Android](docs/img/android-inicio.png) | ![TV ao vivo no Android](docs/img/android-tv.png) |

| Mundo | Ajustes e atualização |
|---|---|
| ![Mundo no Android](docs/img/android-mundo.png) | ![Ajustes no Android](docs/img/android-ajustes.png) |

## ⬇️ Instalação

### Windows 10/11
1. Baixe o **[Instalador](https://github.com/XerifeTech-code/xerife-tv/releases/latest/download/XerifeTV-Instalador.exe)** e execute, ou baixe a versão **[Portátil](https://github.com/XerifeTech-code/xerife-tv/releases/latest/download/XerifeTV-Portatil.exe)** (não precisa instalar).
2. Se o Windows mostrar o aviso azul do SmartScreen, clique em **Mais informações → Executar assim mesmo** (o programa ainda não tem assinatura digital paga).
3. Abra e espere a primeira carga das listas (cerca de 1 minuto).

### Android (celular, tablet, TV Box, Android TV / TCL)
1. Baixe o **[XerifeTV-Android.apk](https://github.com/XerifeTech-code/xerife-tv/releases/latest/download/XerifeTV-Android.apk)** (cerca de 6 MB).
2. Abra o arquivo e, se o Android pedir, permita **"instalar apps desconhecidos"** para o navegador ou gerenciador de arquivos usado.
3. Em TV Box sem navegador: copie o APK por pen drive ou envie pela rede e abra pelo gerenciador de arquivos.
4. Requisito: **Android 5.0 ou mais novo**. O app foi feito leve, para aparelhos antigos.

## 🕹️ Como usar

**Controle remoto / teclado**

| Tecla | No menu e nas listas | No player |
|---|---|---|
| Setas | Navegar | ↑ ↓ trocam de canal |
| OK / Enter | Abrir | Abre a lista de canais |
| Voltar / Esc | Voltar | Sair do canal |
| 0 a 9 | Abre o canal pelo número | Abre o canal pelo número |
| Menu | — | Trocar de fonte do canal |
| Segurar OK (Android) | Opções (favoritar) | — |

**Toque (Android)**: toque abre; arrastar para os lados rola as fileiras; **dentro do canal, arrastar para cima ou para a esquerda vai ao próximo canal**, para baixo ou direita volta ao anterior.

**Teclas no Windows**: `/` busca · `F` favorita (no cartão) ou tela cheia (no player) · `PgUp/PgDn` troca de canal · `M` mudo · `L` legenda · `←/→` voltam e avançam 10 s nos filmes · `Espaço` pausa.

## 🧠 Como ele nunca fica sem funcionar

1. **Fontes fixas** abertas (iptv-org, Free-TV e outras), cada uma com espelhos (GitHub e jsDelivr).
2. **Descoberta automática**: procura no GitHub repositórios novos com listas brasileiras e testa os arquivos encontrados.
3. **Cópia local da última lista boa**: se a internet ou a fonte cair, usa a cópia guardada.
4. **Teste em segundo plano** de cada canal; um robô testa todos os links e publica o resultado, que o app baixa pronto. Canal que cai muito perde pontos e desce.
5. **Canais repetidos** viram um só, com várias fontes para troca automática. Se nenhuma abrir, o app vai para um canal parecido que esteja funcionando.
6. **Filtros**: conteúdo adulto é sempre bloqueado; na TV brasileira, canais de outros países são deixados de fora.
7. Você pode **adicionar sua própria lista M3U** em Ajustes / Listas.

## 🔄 Atualizações

O app verifica sozinho se há versão nova (ao abrir e de tempos em tempos). Se houver, mostra o aviso na tela:
- **Windows:** baixa e instala por cima (instalador) ou baixa o novo portátil.
- **Android:** baixa o APK e abre a instalação. Como todo APK atualizado, o Android pede a confirmação.

Cada versão fica na página de [Releases](https://github.com/XerifeTech-code/xerife-tv/releases).

## ⚠️ Avisos importantes

- O Xerife TV **não hospeda, não vende e não fornece conteúdo**. Ele apenas lê listas públicas feitas por terceiros e organiza o que está nelas.
- Muitas listas públicas misturam canais livres com canais de TV paga. **Use apenas o que você tem direito de assistir.** O responsável pelo conteúdo reproduzido é quem o usa.
- Boa parte dos links de listas abertas **cai, fica lento ou é bloqueado por região**. Por isso existe o teste automático e a ordem "funcionando primeiro". É normal alguns canais não abrirem.
- Filmes e séries dependem do que as listas oferecem; o catálogo muda de acordo com as fontes encontradas.
- Os testes foram feitos no Windows 11 e num tablet Android. **TV Box antigo e TVs TCL ainda não foram testados de verdade**; se der problema, abra uma [issue](https://github.com/XerifeTech-code/xerife-tv/issues) dizendo o modelo do aparelho.

## 🧩 Componentes livres

O app do Windows inclui o [FFmpeg](https://ffmpeg.org) (licença GPL v3, via [ffmpeg-static](https://github.com/eugeneware/ffmpeg-static)) para tocar formatos como AC3, DTS, HEVC e AVI, além de [hls.js](https://github.com/video-dev/hls.js) e [Electron](https://www.electronjs.org).

## 🐞 Problemas ou ideias

Abra uma [issue](https://github.com/XerifeTech-code/xerife-tv/issues) com: aparelho e versão do Android/Windows, versão do Xerife TV (em Ajustes → Sobre) e o que aconteceu.

## 📌 Versões

- **1.2.0** — Pastas do Google Drive dentro do app, com legendas e troca automática entre cópias repetidas; Pluto TV Brasil e outros canais gratuitos oficiais, guia de programação, clássicos do cinema, modo criança, canal por número, troca automática quando um canal cai, repetidos unidos num só e teste de canais bem mais certeiro.
- **1.1.1** — canais que funcionam vêm primeiro (resultado de fábrica + teste no aparelho), aba **Mundo** com 12 idiomas, mais listas do Brasil, arrastar o dedo para trocar de canal, só banners.
- **1.0.0** — primeira versão: PC e Android, categorias, capinhas, atualização na tela.

---

<div align="center">

Criado por **Xerife Tech** · [YouTube @xerifetech](https://www.youtube.com/@xerifetech) · [xerifetech.com](https://xerifetech.com)

</div>
