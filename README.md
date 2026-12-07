# 🗂️ TeamFlow

> 🚧 **Em desenvolvimento**

Sistema de gerenciamento de tarefas para equipes: organizar projetos, distribuir tarefas entre os membros e acompanhar o andamento do time.

## 🧱 Estrutura

```
TeamFlow/
├── Backend/                    # API em Spring Boot
└── FrontEnd/teamflow-frontend/ # Aplicação Angular
```

## 🛠️ Tecnologias

**Back-end:** Java · Spring Boot · Spring Web · Spring Security · Spring Data JPA · Bean Validation · PostgreSQL · Flyway · Lombok · Maven

**Front-end:** Angular · TypeScript · SCSS

## ▶️ Como executar

**Back-end** (precisa de um PostgreSQL rodando):

```bash
cd Backend
./mvnw spring-boot:run
```

**Front-end:**

```bash
cd FrontEnd/teamflow-frontend
npm install
npm start   # http://localhost:4200
```

## 🗺️ Próximos passos

- [ ] Cadastro e autenticação de usuários (Spring Security)
- [ ] CRUD de equipes, projetos e tarefas
- [ ] Migrations do banco com Flyway
- [ ] Telas do quadro de tarefas no Angular

---
Feito por [Luis Guilherme](https://github.com/lguimorais)
