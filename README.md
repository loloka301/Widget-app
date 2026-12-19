# 🧸 Widget Ursinho (Desktop Widget)

Um widget fofo e animado para a área de trabalho do Windows, construído com **Electron**, **HTML** e **CSS**. As ilustrações foram desenhadas à mão (em camadas separadas com fundo transparente) e animadas em estilo móbile diretamente com CSS.

## Prévia e Demonstração

| Prévia | Demonstração |
| :---: | :---: |
| ![Prévia do Widget Ursinho](assets/preview.png) | ![Animação do Widget Ursinho](assets/demo.gif) |

## ✨ Funcionalidades

- Janela **sem bordas** (`frame: false`) e **fundo transparente** (`transparent: true`).
- Pode ser **arrastado** livremente pela tela (`-webkit-app-region: drag`).
- Animações suaves em loop usando `@keyframes` e hierarquia de camadas (a estrela fica fixa no topo enquanto o urso, a nuvem e o papel balançam juntos como um móbile).
- Efeito sutil de brilho nas estrelinhas da nuvem.
- Não depende de lógica complexa de JavaScript no front-end — toda a animação é feita via CSS.

## 🛠️ Tecnologias Utilizadas

- [Node.js](https://nodejs.org/)
- [Electron](https://www.electronjs.org/)
- HTML5 e CSS3 (Keyframes, Transform, Flexbox)

## 📂 Estrutura do Projeto

```text
widget-app/
├── assets/
│   ├── estrela.png
│   ├── corda-urso.png
│   ├── orelhas.png
│   ├── cabeca-urso.png
│   ├── corda-nuvem.png
│   ├── nuvem.png
│   ├── estrelas-nuvem.png
│   ├── corda-papel.png
|   ├── icon.ico
│   └── papel.png
├── index.html
├── styles.css
├── main.js
├── package.json
└── README.md
```

## 🚀 Como rodar o projeto localmente

### Pré-requisitos
- Ter o **Node.js** (versão LTS) instalado no computador.

### Passo a passo
1. Clone este repositório ou baixe os arquivos:
   ```bash
   git clone [https://github.com/loloka301/Widget-app.git]
   ```
2. Entre na pasta do projeto:
   ```bash
   cd widget-app
   ```
3. Instale as dependências:
   ```bash
   npm install
   ```
4. Execute o aplicativo:
   ```bash
   npm run start
   ```

## 📦 Como gerar o arquivo `.exe` (Windows)

Se quiser transformar o widget em um aplicativo executável portátil (com o `electron-builder` configurado no `package.json`):

```bash
npm run dist
```

O executável será gerado dentro da pasta `dist/`.

## 🎨 Créditos

- Arte e conceito visual feitos no **ibisPaint**.
- Inspirado no tutorial da Nashallery "How to code your first cute application from scratch (beginner friendly & aesthetic :3)" onde ela ensina a criar um calendario usando electron (https://youtu.be/btxGSJ3Dh8E?si=sfoOX1x1PDyXGd3o)

---
Feito com 💜
