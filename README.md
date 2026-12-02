<div align="center">

<img src="docs/telas/icone.png" width="96" alt="Ícone do ENSINANDO A LER">

# ENSINANDO A LER

**Aplicativo web de alfabetização com jogos para conhecer as letras, escrever com o dedo, formar palavras e falar em voz alta.**

</div>

<div align="justify">

## 1 O QUE É

O ENSINANDO A LER é um aplicativo web de alfabetização infantil, publicado no GitHub Pages e instalável no celular, no tablet ou no computador. A criança reconhece letras (vogais e consoantes, maiúsculas e minúsculas), escreve com o dedo, aprende a ordem do alfabeto, junta sílabas, forma e lê palavras e fala em voz alta, sempre acompanhada por um avatar que conversa por voz natural.

O aplicativo destina-se ao uso em casa, com o acompanhamento dos pais, que dispõem de uma área própria para configurar o jogo e acompanhar o progresso. Todo o conteúdo funciona sem internet depois do primeiro acesso.

## 2 O QUE FAZ

- **Caminho guiado (Aventura)**: apresenta uma letra por vez, passando pelas etapas de conhecer, repetir, escrever, encontrar, falar e jogar.
- **Conhecer as letras**: Alfabeto, Cantar o alfabeto, Encontre a letra, Achar o par (Aa), Memória Aa e Balões.
- **Falar em voz alta**: Que letra é essa?, Repita comigo, Desafio de voz por fases, Mostre e fale e Motor do R, com reconhecimento de voz pelo microfone.
- **Brincar com os sons**: Tambor das sílabas, Fala de robô, Mesmo som e Vogal que falta, jogos de consciência fonológica que preparam para a leitura.
- **Ordem das letras**: Trem das letras, Ligue as letras e Labirinto, com as vogais, o alfabeto ou o nome da criança.
- **Escrever e montar**: escrita com o dedo sobre o traçado da letra, escrita do próprio nome, blocos de vogais e formação de palavras.
- **Ler**: Sílabas, Começa com…, Leia e escolha e Corrida do tempo.
- **Recompensas**: uma estrela por acerto, um adesivo a cada dez estrelas e troféus de bronze, prata ou ouro por brincadeira concluída.
- **Vozes naturais**: oito vozes (quatro femininas e quatro masculinas) geradas no próprio aparelho, além da possibilidade de gravar a voz dos pais para qualquer fala.
- **Área dos pais**: nome, menino ou menina, avatar, dificuldade, vozes, gravações e resumo do progresso com sugestão do que treinar no dia.

## 3 TELAS

<p align="center"><b>Figura 1 – Tela inicial</b></p>
<p align="center"><img src="docs/telas/01-tela-inicial.png" width="900" alt="Tela inicial"></p>
<p align="center"><sub>Fonte: captura de tela do ENSINANDO A LER (2026).</sub></p>

## 4 COMO INSTALAR

O aplicativo não precisa de instalador. O endereço oficial é <https://regivaldsud.github.io/ensinando-a-ler/>, que sempre abre a versão mais recente publicada. Pelo SIGERALL, o cartão "Ensinando a Ler" (aba APPS) abre esse mesmo endereço.

No celular ou no tablet, depois de aberto no Chrome, use o menu ⋮ e a opção "Adicionar à tela inicial" para instalar o aplicativo. No computador, também é possível abrir a cópia local com duplo clique em `ABRIR - Ensinando a Ler.bat`, que serve o aplicativo em `http://localhost:8790/` (use Chrome ou Edge).

## 5 COMO USAR

1. Abra o aplicativo e, na Área dos pais (⚙️), informe o nome da criança, escolha o avatar, a dificuldade e a voz.
2. Na primeira vez, aguarde o download da voz natural; depois o aplicativo funciona sem internet.
3. Comece pela Aventura ou escolha uma brincadeira pelo objetivo (conhecer, falar, sons, ordem, escrever ou ler).
4. Nas atividades de falar, permita o uso do microfone; quando o reconhecimento falhar, os pais usam os botões "✔ Acertou" e "✖ Ainda não".
5. Acompanhe estrelas, adesivos, troféus e o resumo do progresso na Área dos pais.

## 6 DADOS E SEGURANÇA

Tudo fica no próprio aparelho: configurações e progresso no armazenamento local do navegador e gravações e falas prontas no IndexedDB. As vozes naturais são geradas no próprio aparelho; os modelos de voz são baixados uma única vez (cerca de 330 MB no computador) e depois ficam guardados. O reconhecimento de voz é o do navegador (no Chrome, usa o serviço do Google). Limpar os dados do site no navegador apaga o progresso e as gravações.

Para que o microfone e a voz natural funcionem no celular, o aplicativo precisa ser aberto por endereço `https`, como o do GitHub Pages.

## 7 DESENVOLVIMENTO

Tecnologias: HTML, CSS e JavaScript sem etapa de build (`index.html`, `css/`, `js/`), Service Worker (`sw.js`) e manifesto (`manifest.webmanifest`) para funcionamento offline e instalação; vozes neurais Kokoro e Piper executadas no navegador com ONNX Runtime Web.

Estrutura:

- `index.html`, `css/` e `js/`: o aplicativo (não requer instalação de dependências);
- `css/espaco.css`: tema espacial do painel inicial e da abertura;
- `assets/3d/`: peças 3D renderizadas no Blender (letras, blocos, robô, troféus, trem, carro e outras);
- `assets/3d/avatar/tico.blend` e `tico.glb`: o robô Tico em 3D, com esqueleto e sete animações (parado, acenar, falar, ouvir, pular, dançar e voar);
- `tools/blender/`: scripts que geram as peças 3D.

Para refazer o avatar depois de alterar o desenho:

```bash
blender -b -P tools/blender/tico.py -- all <pasta>
python tools/blender/tico_folhas.py <pasta>
node tools/montar-meta.js
```

Depois de renderizar novamente as peças 3D, execute `node tools/montar-meta.js` para atualizar `js/assets-meta.js`. Instruções de uso para a família estão em [LEIA-ME.md](LEIA-ME.md).

</div>

---

<div align="center"><sub>Família SIGER — abre e atualiza pelo SIGERALL.</sub></div>
