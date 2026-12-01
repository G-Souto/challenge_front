# 🚗 CarDoctor — Challenge FIAP (Sprint de Front-end)

Primeira versão do front-end do **CarDoctor**, desenvolvida para o **Challenge FIAP 2024**: uma plataforma que ajuda motoristas a entender a "saúde" do carro e a fazer um **pré-diagnóstico** antes de ir à oficina, com um **assistente virtual (IBM Watson)** integrado.

> 🔗 A versão evoluída do projeto, com API, autenticação e deploy, está em **[G-Souto/CarDoctor](https://github.com/G-Souto/CarDoctor)** — [car-doctor-xi.vercel.app](https://car-doctor-xi.vercel.app/)

---

## ✨ Funcionalidades

- 🏠 **Home** com apresentação do serviço
- 🤖 **Chatbot IBM Watson Assistant** carregado na página para o autodiagnóstico
- 🚘 **Meus veículos**: CRUD no front (cadastrar, editar e remover modelo, ano, placa, quilometragem e tipo)
- 📝 **Cadastro** e 🔐 **Login** de usuário
- 👥 **Sobre** com a equipe do projeto

---

## 🛠️ Tecnologias

- **Next.js 14** (App Router)
- **React 18** com Hooks (`useState`, `useEffect`)
- **TypeScript** (incluindo tipagem do `window` para o Watson)
- **CSS** por página + **Tailwind CSS**
- **IBM Watson Assistant** (web chat)

---

## 📁 Estrutura

```text
src/
├── app/
│   ├── page.tsx        # Home + script do Watson Assistant
│   ├── veiculos/       # CRUD de veículos
│   ├── cadastro/
│   ├── login/
│   ├── sobre/
│   ├── estilos/        # CSS de cada página
│   └── types.ts        # Tipagem do watsonAssistantChatOptions
└── components/header.tsx
```

---

## ▶️ Como rodar

```bash
git clone https://github.com/G-Souto/challenge_front.git
cd challenge_front
npm install
npm run dev
```

Acesse **http://localhost:3000**.

---

## 📚 O que aprendi

- Integrar um **script de terceiros** (Watson) em um componente React, com limpeza no `useEffect`
- Controlar formulário e lista com estado local (criação e edição no mesmo form)
- Estender tipos globais do navegador com TypeScript

---

## 👨‍💻 Autor

**Gustavo Souto de Melo** — [LinkedIn](https://www.linkedin.com/in/gustavo-souto-melo) · [GitHub](https://github.com/G-Souto)
