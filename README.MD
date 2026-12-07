# 🎬 Catálogo de Filmes — Universo Jogos Vorazes

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

## 👨‍💻 Sobre o Projeto

Este projeto foi criado por **João** como parte dos estudos em desenvolvimento web no curso de **Desenvolvimento de Sistemas**.

A ideia foi construir um catálogo temático, organizado e fácil de navegar reunindo os filmes da saga **Jogos Vorazes**. Aqui, coloquei em prática como estruturar informações variadas — como textos, imagens, vídeos e áudios — de um jeito limpo, interativo e acessível.

---

## 📋 O que você encontra no catálogo

A página é dividida entre os filmes já lançados (*Jogos Vorazes*, *Em Chamas* e *A Cantiga dos Pássaros e das Serpentes*) e uma seção especial **"Em Breve"** dedicada ao lançamento *Jogos Vorazes: Amanhecer na Colheita* (novembro de 2026). Para cada produção, o usuário tem acesso a:

- **Cartazes** e **sinopses** completas.
- **Elenco principal** com os respectivos personagens.
- **Trailers oficiais** incorporados do YouTube para assistir direto na página.
- **Datas de lançamento** e período de exibição nos cinemas.
- **Áudio resenha** com player nativo para ouvir no próprio navegador.
- **Easter Egg interativo:** Um botão secreto com o **Broche do Tordo** que toca a música tema *"The Hanging Tree"* e exibe uma mensagem oculta ao ser clicado.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** (estruturação semântica e tabelas de dados)
- **CSS3** (estilização e layout)
- **JavaScript** (manipulação do DOM e controle de áudio do *easter egg*)

### Por que desenvolver sem frameworks?
Escolhi construir este projeto **utilizando apenas tecnologias nativas da web**, sem bibliotecas externas. Dominar a base é essencial antes de partir para ferramentas mais complexas, garantindo:
1. **Domínio dos fundamentos:** Entender na prática como o navegador organiza tabelas, iframes, mídias e eventos de clique.
2. **Carregamento leve e rápido:** Sem arquivos pesados extras, a página abre de forma instantânea.
3. **Código limpo e organizado:** Estrutura clara e fácil de manter.

---

## ♿ Organização e Boas Práticas

Durante a criação do site, houve um cuidado especial para manter o código bem estruturado:

- **HTML Semântico:** Uso consciente das tags adequadas para cada função — como `<main>`, `<header>`, players nativos (`<audio>`), botões interativos (`<button>`) e tabelas estruturadas (`<table>`, `<thead>`, `<tbody>`, `<th>`, `<td>`) usadas especificamente para organizar os dados dos filmes.
- **SEO e Metadados:** Configuração de idioma (`lang="pt-BR"`) e meta tags de descrição para melhor indexação nos motores de busca.

---

## 📁 Estrutura de Pastas

```text
📦 catalogo_filme_teste
 ┣ 📂 src
 ┃ ┣ 📂 audio
 ┃ ┃ ┣ 📜 audio1.mp3
 ┃ ┃ ┣ 📜 audio2.mp3
 ┃ ┃ ┣ 📜 audio3.mp3
 ┃ ┃ ┗ 📜 musica.mp3
 ┃ ┣ 📂 css
 ┃ ┃ ┗ 📜 main.css
 ┃ ┗ 📂 img
 ┃   ┗ 📜 tordo.png
 ┣ 📜 index.html
 ┣ 📜 package.json
 ┗ 📜 README.md