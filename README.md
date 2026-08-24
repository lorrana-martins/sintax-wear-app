# SyntaxWear

Loja virtual de calcados desenvolvida em React para apresentar produtos da marca SyntaxWear. A aplicacao possui catalogo, paginas de produto, categorias, area institucional, formularios de autenticacao e carrinho de compras persistido no navegador.

## Funcionalidades

- Pagina inicial com hero, categorias e galeria de produtos.
- Listagem de produtos com navegacao para detalhes.
- Filtro de produtos por categoria.
- Carrinho lateral com adicao, remocao e ajuste de quantidade.
- Persistencia do carrinho usando `localStorage`.
- Paginas de login e cadastro com formularios validados.
- Formulario de CEP integrado a API publica ViaCEP.
- Layout responsivo para desktop e dispositivos moveis.

> O catalogo usa dados locais em `src/mocks`. Login, cadastro, checkout e botao de login com Google ainda nao possuem integracao com backend.

## Tecnologias

- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- TanStack Router
- React Hook Form
- Zod
- React Icons

## Pre-requisitos

- Node.js 20.19 ou superior
- npm

## Como rodar

1. Clone o repositorio e acesse a pasta do projeto:

	```bash
	git clone <url-do-repositorio>
	cd syntax-wear-app
	```

2. Instale as dependencias usando o lockfile:

	```bash
	npm ci
	```

3. Inicie o servidor de desenvolvimento:

	```bash
	npm run dev
	```

4. Abra no navegador a URL exibida pelo Vite, normalmente `http://localhost:5173`.

## Scripts disponiveis

| Comando | Descricao |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento com Vite. |
| `npm run build` | Executa a verificacao TypeScript e gera a build de producao. |
| `npm run lint` | Analisa o projeto com ESLint. |
| `npm run preview` | Serve localmente a build de producao. |

Para testar a versao de producao:

```bash
npm run build
npm run preview
```

## Rotas principais

| Rota | Conteudo |
| --- | --- |
| `/` | Pagina inicial |
| `/products` | Catalogo de produtos |
| `/products/:productId` | Detalhes de um produto |
| `/products/category/:category` | Produtos de uma categoria |
| `/about` | Sobre a SyntaxWear |
| `/our-stores` | Nossas lojas |
| `/sign-in` | Login |
| `/sign-up` | Cadastro |

## Estrutura do projeto

```text
src/
├── assets/       # Fontes e imagens
├── components/   # Componentes reutilizaveis da interface
├── contexts/     # Estado global do carrinho
├── interfaces/   # Tipos da aplicacao
├── mocks/        # Produtos e categorias locais
├── pages/        # Paginas e rotas do TanStack Router
├── styles/       # Estilos globais e tema Tailwind
└── utils/        # Validadores e formatadores
```

## Observacoes

- Nao e necessario configurar variaveis de ambiente para executar a aplicacao.
- A consulta de CEP depende de acesso a internet para chamar `https://viacep.com.br`.
- O carrinho fica salvo com a chave `@SyntaxWear:cart` no armazenamento local do navegador.
