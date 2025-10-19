Link do video: https://youtu.be/0qzILi1uKd0

Aplicação CRUD Completa: Gerenciamento de Produtos (Node.js/Supabase & Angular)
Este projeto apresenta uma solução completa para o gerenciamento de produtos através de um sistema CRUD (Criar, Ler, Atualizar, Deletar). A arquitetura é moderna, separando claramente o backend (API) do frontend (Interface do Usuário).

. Estrutura e Tecnologias
O projeto está dividido em duas partes principais, localizadas nos diretórios:

backend/: A API RESTful, o "cérebro" da aplicação.

Tecnologias: Node.js com Express e persistência de dados via Supabase (PostgreSQL).

frontend/: A aplicação web interativa.

Tecnologias: Angular para o framework e Angular Material para os componentes de UI (User Interface).

1. Backend: Node.js, Express & Supabase
- Visão Geral da API
O backend é uma API RESTful robusta, construída para expor os endpoints necessários para as operações CRUD na tabela products do Supabase. A arquitetura é modular, utilizando rotas, controladores e serviços para maior organização e manutenibilidade.

- Dependências Chave
Express: O micro-framework fundamental para criar a API.

@supabase/supabase-js: O cliente oficial para se comunicar com o banco de dados Supabase.

dotenv: Simplifica o gerenciamento de configurações sensíveis via arquivo .env.

cors: Essencial para permitir que o frontend (em uma porta diferente) acesse a API.

- Preparação e Configuração
Para colocar o backend em funcionamento:

Clone o código e navegue até o diretório backend/.

Execute npm install para baixar todas as dependências.

Configuração do Supabase: Crie o arquivo .env na raiz de backend/ e preencha com suas credenciais:

PORT=3000
SUPABASE_URL= "https://yozfoxjmthdzhmqalscq.supabase.co"

SUPABASE_ANON_KEY= "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InlvemZveGptdGhkemhtcWFsc2NxIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTk2OTc0NjcsImV4cCI6MjA3NTI3MzQ2N30.eEcIhOOhSwCiAvzy8MIRvtN7G_RAtvBBdxWYeocgPIs"
Estrutura do BD: Garanta que a tabela products esteja criada no seu projeto Supabase com este script SQL:

SQL

CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL,
  description TEXT,
  price NUMERIC
);
Inicialização
Basta executar o comando:

Bash

npm start
A API estará acessível em http://localhost:3000/api/products.

2. Frontend: Angular & Angular Material
 - Visão Geral da Interface
O frontend é uma Single Page Application (SPA) desenvolvida em Angular que se comunica com a API do backend. Ele oferece uma experiência de usuário moderna e responsiva graças aos componentes do Angular Material (tabelas, formulários, etc.) para todas as operações CRUD.

- Dependências Chave
Angular CLI: A ferramenta essencial para desenvolver, construir e gerenciar o projeto Angular.

Angular Material: A biblioteca de UI que implementa o Material Design.

RxJS: Utilizado para gerenciar a assincronicidade e fluxos de dados, especialmente na comunicação com a API.

- Preparação e Configuração
Para configurar o frontend:

Clone o código e navegue até o diretório frontend/.

Execute npm install para instalar as dependências do projeto.

Configuração da API: Verifique o arquivo de ambiente (src/environments/environment.ts ou similar) para confirmar que o URL da API (http://localhost:3000/api/products) está corretamente configurado para consumo.

- Inicialização
Para iniciar a aplicação em modo de desenvolvimento:

Bash

ng serve
A interface do usuário será carregada em http://localhost:4200 no seu navegador.

- Guia de Uso
Para testar a aplicação de ponta a ponta:

Inicie o Backend (npm start no diretório backend/).

Inicie o Frontend (ng serve no diretório frontend/).

Acesse http://localhost:4200 e comece a cadastrar produtos através da interface.
