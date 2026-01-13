<div align="center">
  <h1>Support Tickets</h1>

  <p>
    API para gerenciamento de tickets de suporte técnico
  </p>

  <p>
    <a href="#️-tecnologias">Tecnologias</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#-projeto">Projeto</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#-estrutura">Estrutura</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#-api">API</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#️-configuração">Configuração</a>
  </p>

</div>

---

## 🛠️ Tecnologias

- Node.js
- JavaScript
- HTTP (core module)
- File System (fs)
- Crypto (UUID)

---

## 💡 Projeto

A **Support Tickets** é uma API REST desenvolvida para gerenciar chamados de suporte técnico.
Ela permite registrar solicitações, acompanhar o status dos tickets, aplicar filtros, atualizar informações e encerrar atendimentos com uma solução. O projeto foi desenvolvido com **Node.js puro**, sem Express ou frameworks.

### Funcionalidades

- Criar tickets de suporte
- Listar todos os tickets
- Filtrar tickets por status (open / closed)
- Atualizar dados do ticket
- Encerrar um ticket com solução
- Excluir tickets
- Persistência dos dados em arquivo

### Aplicação

- HTTP
- Middlewares
- Roteamento
- Manipulação de requisições
- Persistência de dados em arquivo

---

## 📁 Estrutura

```
src/
├── controllers/        # Regras de negócio das rotas
├── database/           # Persistência em arquivo
├── middlewares/        # JSON handler e route handler
├── routes/             # Definição das rotas
├── utils/              # Manipulação de query params e rotas dinâmicas
└── server.js           # Inicialização do servidor
```

---

## 🌐 API

### Criar Ticket

`POST /tickets`

```json
{
  "equipment": "Computador",
  "description": "Computador não liga",
  "user_name": "Thales Amaral"
}
```

---

### Listar Tickets

`GET /tickets`

Parâmetro opcional:

```
/tickets?status=open
/tickets?status=closed
```

---

### Atualizar Ticket

`PUT /tickets/:id`

```json
{
  "equipment": "Teclado Mecânico",
  "description": "Tecla X não funciona"
}
```

---

### Fechar Ticket

`PATCH /tickets/:id/close`

```json
{
  "solution": "Equipamento trocado"
}
```

---

### Excluir Ticket

`DELETE /tickets/:id`

---

<br>

## ⚙️ Configuração

### Inicie o servidor:

```
npm run dev
```

Será iniciado em:

```
http://localhost:3333/tickets
```

---

<br>

## 👨‍💻 Créditos

Thales Amaral Lima.

Aplicação desenvolvida na Formação Fullstack da Rocketseat.
