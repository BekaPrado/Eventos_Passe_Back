# PASSE. Eventos — Backend

API REST desenvolvida em **Node.js (Express)** para gerenciamento de eventos, categorias, empresas, participantes, cupons e login administrativo.

## Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [Pré-requisitos](#️-para-executar)
- [Instalação](#️-executando)
- [Configuração do Banco de Dados](#-banco-de-dados)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Endpoints da API](#-endpoints-da-api)
- [Exemplos de Uso](#️-exemplos-de-uso)
- [Códigos de Erro](#️-códigos-de-erro)
- [Autora](#-autora)

---

## 📄 Sobre o Projeto

Este projeto é a **API RESTful** do sistema de venda de ingressos **PASSE.** (legado: 100Open).  
Ela centraliza o CRUD de eventos e categorias, o cadastro de empresas/participantes na compra, validação de cupons e o login do painel administrativo.

### Funcionalidades

- ✅ Login do administrador
- ✅ CRUD de categorias
- ✅ CRUD de eventos (criar, listar, buscar, atualizar, cancelar e excluir)
- ✅ Cadastro de empresa (comprador) vinculada a um evento
- ✅ Cadastro de participantes por empresa (mín. 1 / máx. = limite do evento)
- ✅ CRUD / validação de cupons por evento
- ✅ Listagem de compras (empresas + participantes) por evento
- ✅ Exportação de compras para Excel
- ✅ Validação de campos obrigatórios
- ✅ Respostas padronizadas em JSON
- ✅ CORS liberado para o frontend

---

## 🖱️ Tecnologias Utilizadas

| Tecnologia | Uso |
|---|---|
| **Node.js** | Runtime |
| **Express** | Framework HTTP / rotas |
| **MySQL** | Banco de dados relacional |
| **Prisma** | ORM / acesso ao banco |
| **CORS** | Liberação de origem cruzada |
| **body-parser** | Parse de JSON no body |
| **dotenv** | Variáveis de ambiente |
| **ExcelJS** | Exportação de planilha |
| **Postman / Insomnia** | Testes manuais da API |

---

## ⏸️ Para executar...

Você precisa ter instalado:

- **Node.js** 18 ou superior
- **MySQL** 5.7 / 8.x (ou MariaDB)
- **npm**
- Cliente HTTP (Postman / Insomnia / navegador)

Verifique a instalação:

```bash
node -v
npm -v
mysql --version
```

---

## ▶️ Executando...

### Passo 1: Clonar o repositório

```bash
git clone https://github.com/BekaPrado/Conecta_Eventos_back.git
cd Conecta_Eventos_back
```

### Passo 2: Instalar dependências

```bash
npm install
```

### Passo 3: Configurar o `.env`

Crie um arquivo `.env` na raiz (ele **não** vai para o Git):

```env
DATABASE_URL="mysql://USUARIO:SENHA@localhost:3306/NOME_DO_BANCO"
```

Exemplo (sem senha no MySQL local):

```env
DATABASE_URL="mysql://root:@localhost:3306/conecta_eventos"
```

### Passo 4: Gerar o Prisma Client / sincronizar schema

```bash
npx prisma generate
npx prisma db pull
# ou, se for criar/migrar do zero a partir do schema:
# npx prisma migrate dev
```

### Passo 5: Subir a API

```bash
node app.js
```

A API sobe em:

```text
http://localhost:5050
```

URL base dos recursos:

```text
http://localhost:5050/v1/100open
```

---

## 🗄️ Banco de Dados

O schema oficial está em `prisma/schema.prisma`.

### Principais tabelas

| Tabela | Descrição |
|---|---|
| `tbl_admin_login` | Credenciais do painel admin |
| `tbl_categoria` | Categorias dos eventos |
| `tbl_evento` | Eventos / ingressos |
| `tbl_empresa` | Empresa compradora |
| `tbl_participante` | Participantes da compra |
| `tbl_cupom` | Cupons por evento |

### Status de evento

- `ativo`
- `cancelado`
- `excluido`

### Observação

Cadastre pelo menos **1 admin** em `tbl_admin_login` para acessar o painel:

```sql
INSERT INTO tbl_admin_login (id, email, senha)
VALUES (1, 'admin@passe.com', 'sua_senha');
```

---

## 📁 Estrutura do Projeto

```text
Conecta_Eventos_back/
│
├── app.js                      # Entrada da API (rotas + listen :5050)
├── package.json                # Dependências
├── .env                        # DATABASE_URL (local, não versionado)
├── .gitignore
│
├── config/
│   └── db.js                   # Conexão auxiliar
│
├── controller/
│   ├── adminLogin/
│   ├── categoria/
│   ├── cupom/
│   ├── empresa/
│   ├── evento/
│   └── participante/
│
├── model/
│   └── DAO/
│       ├── adminLogin/
│       ├── categoria/
│       ├── cupom/
│       ├── empresa/
│       ├── evento/
│       └── participante/
│
├── modulo/
│   └── config.js               # Mensagens e status codes padronizados
│
└── prisma/
    └── schema.prisma           # Models do banco
```

---

## 🌐 Endpoints da API

**URL Base:** `http://localhost:5050/v1/100open`

### Admin

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/admin/login` | Login do administrador |

### Categoria

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/categoria` | Lista categorias |
| `GET` | `/categoria/:id` | Busca categoria por ID |
| `POST` | `/categoria` | Cria categoria |
| `PUT` | `/categoria/:id` | Atualiza categoria |
| `DELETE` | `/categoria/:id` | Exclui categoria |

### Evento

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/evento` | Lista eventos |
| `GET` | `/evento/:id` | Busca evento por ID |
| `POST` | `/evento` | Cria evento |
| `PUT` | `/evento/:id` | Atualiza evento |
| `PUT` | `/evento/:id/cancelar` | Cancela evento |
| `DELETE` | `/evento/:id` | Exclui evento |

### Empresa / Compras

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/empresa` | Cadastra empresa (compra) |
| `GET` | `/empresa/evento/:eventoId` | Lista empresas de um evento |
| `GET` | `/exportar-compras` | Exporta compras em Excel |

### Participante

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/participante` | Cadastra participante |
| `GET` | `/participante/empresa/:empresaId` | Lista participantes da empresa |

### Cupom

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/cupom` | Cria cupom |
| `GET` | `/cupom/evento/:eventoId` | Lista cupons do evento |
| `POST` | `/cupom/validar` | Valida cupom |
| `PUT` | `/cupom/:id` | Atualiza cupom |
| `DELETE` | `/cupom/:id` | Exclui cupom |

---

## ‼️ Exemplos de Uso

### Login admin

**Request**

```http
POST http://localhost:5050/v1/100open/admin/login
Content-Type: application/json
```

```json
{
  "email": "admin@passe.com",
  "senha": "sua_senha"
}
```

### Listar eventos

**Request**

```http
GET http://localhost:5050/v1/100open/evento
```

### Criar categoria

**Request**

```http
POST http://localhost:5050/v1/100open/categoria
Content-Type: application/json
```

```json
{
  "nome": "Gala"
}
```

### Criar evento (exemplo)

**Request**

```http
POST http://localhost:5050/v1/100open/evento
Content-Type: application/json
```

```json
{
  "nome": "Gala Pop 2025",
  "descricao": "Noite de celebração e networking",
  "valor": 6600,
  "foto_url": "https://exemplo.com/foto.jpg",
  "categoria_id": 1,
  "data_evento": "2025-11-17",
  "horario_evento": "18:00:00",
  "botao_pagseguro": "<form>...</form>",
  "limite_participantes": 20
}
```

### Cadastrar empresa

**Request**

```http
POST http://localhost:5050/v1/100open/empresa
Content-Type: application/json
```

```json
{
  "nome_empresa": "Empresa Exemplo LTDA",
  "email": "contato@empresa.com",
  "telefone": "(11) 99999-9999",
  "cpf": null,
  "cnpj": "12.345.678/0001-90",
  "logradouro": "Rua das Flores",
  "numero": "100",
  "bairro": "Centro",
  "cidade": "São Paulo",
  "uf": "SP",
  "cep": "01000-000",
  "complemento": null,
  "evento_id": 1,
  "cupom_id": null
}
```

### Cadastrar participante

**Request**

```http
POST http://localhost:5050/v1/100open/participante
Content-Type: application/json
```

```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "telefone": "(11) 98888-7777",
  "genero": "Feminino",
  "empresa_id": 1
}
```

### Validar cupom

**Request**

```http
POST http://localhost:5050/v1/100open/cupom/validar
Content-Type: application/json
```

```json
{
  "codigo": "VIP10",
  "evento_id": 1
}
```

---

## ⚠️ Códigos de Erro

Padronizados em `modulo/config.js`:

| Código | Situação | Descrição |
|---|---|---|
| `400` | Campos obrigatórios | Faltam campos ou estão inválidos |
| `404` | Não encontrado | Registro inexistente |
| `415` | Content-Type inválido | Envie `application/json` |
| `500` | Erro interno | Falha no controller/model |

Respostas de sucesso costumam seguir:

```json
{
  "status": true,
  "status_code": 200,
  "message": "..."
}
```

---

## 👩‍💻 Autora

**Rebeka Marcelino**

- GitHub: [BekaPrado](https://github.com/BekaPrado)
- LinkedIn: [Rebeka Marcelino](https://www.linkedin.com/in/)

### Links relacionados

- Frontend: [Conecta_Eventos_front](https://github.com/BekaPrado/Conecta_Eventos_front)
# Eventos_Passe_Back
