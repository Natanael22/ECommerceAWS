# ECommerceAWS

Projeto de infraestrutura como código em **AWS CDK** com **TypeScript** para uma aplicação de e-commerce baseada em AWS.

Atualmente, o repositório contém a estrutura inicial do CDK e uma função AWS Lambda para consultas de produtos. A implementação do stack principal ainda está em desenvolvimento: a Lambda de produtos foi criada em um stack separado, mas ainda não está conectada ao stack executado pelo entry point do projeto.

## Tecnologias

- AWS CDK 2.124.0
- TypeScript 5.3
- Node.js 18
- AWS Lambda
- Jest e ts-jest
- AWS SDK

## Arquitetura atual

```text
bin/e_commerce_aws.ts
└── ECommerceAwsStack (lib/e_commerce_aws-stack.ts)

lambda/products/productsFetchFunction.ts
└── Handler HTTP preparado para GET /products

lib/productsApp-stack.ts
└── ProductsAppStack
    └── ProductsFechFunction (AWS Lambda Node.js 18)
```

A função `productsFetchFunction` reconhece requisições HTTP com o método `GET` e o recurso `/products`. Para essas chamadas, ela retorna `200` e a mensagem `GET products OK`; demais requisições recebem `400 Bad Request`.

> O nome físico da Lambda é `ProductsFechFunction` e há um possível erro de grafia: "Fech" em vez de "Fetch".

## Estrutura do projeto

```text
.
├── bin/
│   └── e_commerce_aws.ts       # Entry point da aplicação CDK
├── lambda/
│   └── products/
│       └── productsFetchFunction.ts # Handler da Lambda de produtos
├── lib/
│   ├── e_commerce_aws-stack.ts      # Stack principal, atualmente em construção
│   └── productsApp-stack.ts         # Stack da aplicação de produtos
├── test/
│   └── e_commerce_aws.test.ts       # Teste inicial com recursos comentados
├── cdk.json                    # Configuração do CDK
├── jest.config.js              # Configuração do Jest
├── package.json
└── tsconfig.json
```

## Pré-requisitos

- Node.js 18 ou superior
- npm
- AWS CLI configurada
- AWS CDK CLI
- Credenciais AWS com permissão para criar os recursos do projeto

Instale o CDK CLI globalmente, se necessário:

```bash
npm install -g aws-cdk
```

Configure o perfil AWS:

```bash
aws configure
```

## Instalação

Clone o repositório e instale as dependências:

```bash
git clone https://github.com/Natanael22/ECommerceAWS.git
cd ECommerceAWS
npm install
```

## Uso

### Compilar o TypeScript

```bash
npm run build
```

### Executar testes

```bash
npm test
```

### Monitorar alterações no TypeScript

```bash
npm run watch
```

### Visualizar o template gerado

```bash
npx cdk synth
```

### Comparar o deploy atual com o estado definido no código

```bash
npx cdk diff
```

### Implantar na AWS

```bash
npx cdk deploy
```

Na primeira implantação de um projeto CDK em uma conta/região, pode ser necessário executar:

```bash
npx cdk bootstrap
```

### Remover os recursos implantados

```bash
npx cdk destroy
```

## Testes

O Jest está configurado com `ts-jest`. O teste atual é um modelo gerado pelo CDK e não valida recursos reais da infraestrutura.

Para criar testes de infraestrutura, descomente o exemplo em `test/e_commerce_aws.test.ts` e use `Template` de `aws-cdk-lib/assertions` para verificar os recursos sintetizados.

## Próximos passos sugeridos

- Instanciar `ProductsAppStack` no entry point da aplicação.
- Criar API Gateway e integrar a rota `GET /products` à Lambda.
- Corrigir o nome da classe, da função e da implementação (`Fetch` em vez de `Fech`).
- Adicionar persistência de produtos em DynamoDB.
- Implementar operações completas de CRUD.
- Adicionar autenticação e autorização.
- Criar testes unitários para a Lambda e testes de infraestrutura para os stacks.
- Definir `env` para executar o projeto em uma conta e região específicas.

## Observações de segurança

- Não envie credenciais AWS ou arquivos contendo secrets para o repositório.
- Restrinja as permissões IAM às operações realmente necessárias.
- Defina variáveis de ambiente sensíveis por meio de AWS Secrets Manager ou AWS Systems Manager Parameter Store.
