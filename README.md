# 🥗 React Nutri

Aplicação desenvolvida durante o curso de **React** do [Sujeito Programador](https://sujeitoprogramador.com/), consumindo uma API REST e exibindo os posts em cards.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)

## 📖 Sobre o projeto

O **React Nutri** busca posts de uma API pública e os exibe com imagem de capa, título, categoria e subtítulo. Enquanto os dados são carregados, a interface mostra uma mensagem de "Carregando...".

### Funcionalidades

- Consumo de API REST com `fetch`
- Gerenciamento de estado com `useState`
- Efeitos colaterais com `useEffect`
- Estado de carregamento (loading)
- Renderização de listas com `map` e `key`
- Layout estilizado com CSS puro

## 🚀 Tecnologias

- [React 19](https://react.dev/)
- [Vite](https://vite.dev/)
- JavaScript (ES6+)
- CSS3
- ESLint

## ⚙️ Como rodar o projeto

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado
- npm

### Passos

```bash
# Clone o repositório
git clone https://github.com/Rafaelmorales1982/sujeito-programador-consumindo-api.git

# Entre na pasta
cd sujeito-programador-consumindo-api

# Instale as dependências
npm install

# Inicie o servidor de desenvolvimento
npm run dev
```

Acesse `http://localhost:5173` no navegador.

### Scripts disponíveis

| Comando           | Descrição                            |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Inicia o servidor de desenvolvimento |
| `npm run build`   | Gera a build de produção em `dist/`  |
| `npm run preview` | Visualiza a build de produção        |
| `npm run lint`    | Executa o ESLint                     |

## 📡 API

Os dados são obtidos de:

```text
https://sujeitoprogramador.com/rn-api/?api=posts
```

Cada post retorna informações como `titulo`, `capa`, `categoria` e `subtitulo`.

## 📁 Estrutura do projeto

```text
.
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── main.jsx
│   └── style.css
├── index.html
├── package.json
└── vite.config.js
```

## 🌐 Deploy

O projeto pode ser publicado facilmente na [Vercel](https://vercel.com/) ou [Netlify](https://www.netlify.com/):

- **Build command:** `npm run build`
- **Output directory:** `dist`

## 👤 Autor

**Rafael Morales**

- GitHub: [@Rafaelmorales1982](https://github.com/Rafaelmorales1982)
