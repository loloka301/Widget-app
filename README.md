# Widget-kawaii
🧸 Widget Ursinho (Desktop Widget)
Um widget fofo e animado para a área de trabalho do Windows, construído com Electron, HTML e CSS. As ilustrações foram desenhadas à mão (em camadas separadas com fundo transparente) no ibisPaint e animadas em estilo móbile diretamente com CSS.

✨ Funcionalidades
Janela sem bordas (frame: false) e fundo transparente (transparent: true).
Pode ser arrastado livremente pela tela (-webkit-app-region: drag).
Animações suaves em loop usando @keyframes e hierarquia de camadas (a estrela fica fixa no topo enquanto o urso, a nuvem e o papel balançam juntos como um móbile).
Efeito sutil de brilho nas estrelinhas da nuvem.
Não depende de lógica complexa de JavaScript no front-end — toda a animação é feita via CSS.
🛠️ Tecnologias Utilizadas
Node.js
Electron
HTML5 e CSS3 (Keyframes, Transform, Flexbox)
ibisPaint (para a arte e separação das camadas em PNG transparente)
📂 Estrutura do Projeto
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
│   └── papel.png
├── index.html
├── styles.css
├── main.js
├── package.json
└── README.md
🚀 Como rodar o projeto localmente
Pré-requisitos
Ter o Node.js (versão LTS) instalado no computador.
Passo a passo
Clone este repositório ou baixe os arquivos:
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
Entre na pasta do projeto:
cd widget-app
Instale as dependências:
npm install
Execute o aplicativo:
npm run start
📦 Como gerar o arquivo .exe (Windows)
Se quiser transformar o widget em um aplicativo executável portátil (com o electron-builder configurado no package.json):

npm run dist
O executável será gerado dentro da pasta dist/.

🎨 Créditos
Arte e conceito visual feitos no ibisPaint.
Inspirado em tutoriais de widgets fofos com Electron.
Feito com 💜
