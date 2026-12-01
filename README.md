# VassCommerce — Painel de Produtos

Aplicação front-end em React desenvolvida para consumir a API REST do VassCommerce, permitindo listar, filtrar, buscar, cadastrar, editar e excluir produtos.

## Pré-requisitos

- **Node.js** (versão 22 ou 24)
- **Java JDK** (versão 17 ou superior, para executar a API)

## Como executar o projeto

### 1. Colocar a API no ar

No terminal, acesse a pasta onde está o arquivo `vasscommerce-api.jar` e execute:

```bash
java -jar vasscommerce-api.jar
```

Aguarde a mensagem `Started VassCommerceApiApplication`. A API estará disponível em `http://localhost:8080`. Mantenha este terminal aberto.

### 2. Rodar o Front-end

Em outro terminal, acesse a pasta `vasscommerce-web`, instale as dependências e inicie o servidor de desenvolvimento:

```bash
cd vasscommerce-web
cd vasscommerce-web
npm install
npm run dev
```

Acesse `http://localhost:5173` no navegador.

### Comandos adicionais

- `npm run lint` — verifica erros de lint no código
- `npm run build` — gera a versão de produção na pasta `dist/`
- `npm run preview` — executa o build de produção localmente

## Telas e como usar

### Vitrine de Produtos

- **Visualização:** exibe os produtos em cartões com categoria, selo de promoção, preço original riscado, preço promocional e indicador de estoque (`Esgotado` quando zerado).


- **Filtrar por categoria:** selecione uma categoria no filtro para carregar os produtos correspondentes diretamente da API.


- **Buscar por nome:** digite no campo de busca para filtrar os produtos exibidos em tempo real.


- **Cadastrar produto:** clique no botão de novo produto no cabeçalho/vitrine para abrir a tela de cadastro.


- **Editar produto:** clique em **Editar** no cartão do produto para abrir o formulário já preenchido com os dados atuais.


- **Excluir produto:** clique em **Excluir** no cartão do produto para removê-lo da base.

### Formulário de Produto

- Tela única utilizada tanto para **cadastrar** quanto para **editar** produtos.


- Preencha os dados solicitados e salve o formulário para enviar a requisição à API.


- O formulário valida os campos localmente antes do envio e exibe mensagens de erro caso algo esteja inválido.

## Capturas de tela

### Vitrine principal de produtos:
![Vitrine principal de produtos](docs/captura 1.png)

### Adicionando um novo produto:
![Adicionando um novo produto](docs/captura 6.png)

### Buscando produto pelo nome:
![Buscando produto pelo nome](docs/captura 5.png)

### Filtrando produtos por categoria:
![Filtrando produtos por categoria](docs/captura 4.png)

### Confirmação para excluir produto:
![Confirmação para excluir produto](docs/captura 3.png)

### Editando um produto:
![Editando um produto](docs/captura 2.png)

## Organização das pastas

```text
src/
├── App.jsx
├── main.jsx
├── index.css
├── shared/
│   ├── api/
│   │   └── http.js
│   ├── components/
│   │   ├── Aviso.jsx
│   │   ├── Cabecalho.jsx
│   │   ├── Campo.jsx
│   │   └── index.js
│   └── utils/
│       └── formatarMoeda.js
└── features/
    └── catalogo/
        ├── index.js
        ├── components/
        │   ├── FiltroProdutos.jsx
        │   ├── ListaProdutos.jsx
        │   ├── ProdutoCard.jsx
        │   ├── ProdutoCard.module.css
        │   ├── ProdutoForm.jsx
        │   └── index.js
        ├── hooks/
        │   ├── useCategorias.js
        │   ├── useProduto.js
        │   └── useProdutos.js
        ├── pages/
        │   ├── CatalogoPage.jsx
        │   └── ProdutoFormPage.jsx
        ├── services/
        │   ├── categoriasService.js
        │   └── produtosService.js
        └── utils/
            └── produtoFormulario.js
```