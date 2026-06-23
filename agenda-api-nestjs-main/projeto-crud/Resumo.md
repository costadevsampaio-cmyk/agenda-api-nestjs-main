# 📘 Documentação do Projeto – API de Agenda (NestJS + Prisma)

## 🧠 Visão Geral

Este projeto consiste em uma API REST de uma agenda de contatos, desenvolvida utilizando:

* **NestJS** → framework backend estruturado em módulos
* **Prisma ORM** → acesso e manipulação do banco de dados
* **PostgreSQL** → banco de dados relacional
* **class-validator** → validação de dados recebidos nas requisições
* **class-transformer** → transformação de tipos (ex: string → number)

---

# 🧱 Arquitetura do Projeto

A aplicação segue a arquitetura modular do NestJS:

```
src/
 ├── users/
 ├── contacts/
 ├── prisma/
 ├── app.module.ts
 ├── main.ts
```

Cada módulo é responsável por uma parte específica da aplicação.

---

# 👤 Módulo de Usuários (Users)

Responsável pelo gerenciamento dos usuários do sistema.

## 📁 users.controller.ts

Define as rotas da API relacionadas aos usuários.

### Funções:

* **POST /users**

  * Cria um novo usuário

* **GET /users**

  * Retorna todos os usuários

* **GET /users/:id**

  * Retorna um usuário específico

* **PUT /users/:id**

  * Atualiza um usuário

* **DELETE /users/:id**

  * Remove um usuário

---

## 📁 users.service.ts

Contém a lógica de negócio e comunicação com o banco via Prisma.

### Funções:

* **create(data)**

  * Cria um usuário no banco

* **findAll()**

  * Lista todos os usuários

* **findOne(id)**

  * Busca usuário por ID

* **update(id, data)**

  * Atualiza dados do usuário

* **remove(id)**

  * Remove usuário

---

## 📁 DTOs (Data Transfer Objects)

### create-user.dto.ts

Valida os dados recebidos na criação:

* `name` → obrigatório (string)
* `email` → formato de email válido
* `password` → mínimo de 6 caracteres

### update-user.dto.ts

* Permite atualização parcial (campos opcionais)

---

# 📇 Módulo de Contatos (Contacts)

Responsável pelos contatos associados a um usuário.

---

## 📁 contacts.controller.ts

Define as rotas relacionadas aos contatos.

### Funções:

* **POST /contacts**

  * Cria um novo contato

* **GET /contacts**

  * Lista todos os contatos

* **GET /contacts/:id**

  * Busca contato por ID

* **PUT /contacts/:id**

  * Atualiza contato

* **DELETE /contacts/:id**

  * Remove contato

---

## 📁 contacts.service.ts

Responsável pela lógica de negócio dos contatos.

### Funções:

* **create(data)**

  * Cria um contato vinculado a um usuário

* **findAll()**

  * Retorna contatos com dados do usuário (`include: user`)

* **findOne(id)**

  * Busca contato específico

* **update(id, data)**

  * Atualiza contato

* **remove(id)**

  * Remove contato

---

## 📁 DTOs

### create-contact.dto.ts

Valida os dados:

* `name` → obrigatório
* `email` → opcional
* `phone` → obrigatório
* `userId` → inteiro (relacionamento com usuário)

### update-contact.dto.ts

* Permite atualização parcial

---

# 🔌 Módulo Prisma

Responsável pela conexão com o banco de dados.

---

## 📁 prisma.service.ts

Extende o `PrismaClient` e gerencia a conexão.

### Função:

* **onModuleInit()**

  * Executa conexão automática com o banco ao iniciar a aplicação

---

## 📁 prisma.module.ts

* Exporta o PrismaService para ser usado em outros módulos

---

# 🔄 Fluxo de Funcionamento

1. Requisição chega no **Controller**
2. Controller valida dados usando **DTO + class-validator**
3. Controller chama o **Service**
4. Service executa operação no banco via **Prisma**
5. Resultado é retornado ao cliente

---

# ✅ Validação com class-validator

A validação ocorre automaticamente através dos DTOs.

Exemplo:

```ts
@IsNotEmpty()
@IsString()
name!: string;
```

### Principais decorators utilizados:

* `@IsNotEmpty()` → campo obrigatório
* `@IsString()` → valida texto
* `@IsEmail()` → valida email
* `@MinLength()` → tamanho mínimo
* `@IsInt()` → valida número inteiro

---

# 🔄 Transformação com class-transformer

Utilizado para converter tipos automaticamente:

```ts
@Type(() => Number)
userId!: number;
```

Permite transformar valores vindos como string em número.

---

# 🧠 Conclusão

O projeto aplica boas práticas de desenvolvimento backend:

* Arquitetura modular
* Separação de responsabilidades
* Validação de dados
* Integração com banco via ORM

Isso garante um código organizado, escalável e de fácil manutenção.

---
