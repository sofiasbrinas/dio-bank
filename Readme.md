# 🏦 Dio Bank

Desafio proposto por [Nathally Souza](https://github.com/nathyts) no bootcamp Fullstack da DIO.

Projeto desenvolvido com conceitos básicos de **TypeScript**, com foco em Programação Orientada a Objetos: classes, herança, encapsulamento e modificadores de acesso.

---

## Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Tecnologias](#-tecnologias)
- [Pré-requisitos](#-pré-requisitos)
- [Como rodar o projeto](#-como-rodar-o-projeto)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Desafios](#-desafios)
- [Autor](#-autor)
- [Licença](#-licença)

---

## Sobre o projeto

O **Dio Bank** é um projeto de estudo que simula operações básicas de um banco digital, como depósito, saque e empréstimo, utilizando os conceitos fundamentais de TypeScript e orientação a objetos.

## Tecnologias

Este projeto foi desenvolvido utilizando:

- [TypeScript](https://www.typescriptlang.org/)
- [Node.js](https://nodejs.org/)

## Pré-requisitos

Antes de começar, você vai precisar ter instalado em sua máquina:

- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/)
- Um gerenciador de pacotes como `npm` (já incluso no Node.js)

## Como rodar o projeto

**1.** Clone o repositório

```bash
git clone <url-do-repositorio>
```

**2.** Acesse a pasta do projeto

```bash
cd dio-bank
```

**3.** Instale as dependências

```bash
npm install
```

**4.** Execute o projeto

```bash
npm run dev
```

## Estrutura do projeto

```
dio-bank/
├── src/
│   ├── app.ts          # Ponto de entrada da aplicação
│   └── ...              # Classes de conta (DioAccount, CompanyAccount, etc.)
├── package.json
├── tsconfig.json
└── README.md
```

> Ajuste a estrutura acima conforme a organização real das pastas e arquivos do seu projeto.

## Desafios

- [ ] Implementar os métodos de depósito (`deposit`) e saque (`withdraw`) na classe `DioAccount`
  - Os valores dos saldos devem ser alterados, de acordo com o valor informado para depósito
  - Apenas contas com o status `true` e saldo (`balance`) maior que o valor solicitado podem fazer saques

- [ ] Implementar o método de empréstimo (`getLoan`) na classe `CompanyAccount`
  - Os valores do saldo devem ser acrescidos, de acordo com o valor informado para empréstimo
  - Apenas contas com o status `true` podem fazer empréstimo

- [ ] Criar um novo tipo de conta a partir da `DioAccount`
  - Esta conta não deve receber novos atributos
  - Esta conta terá um método de depósito, que acresce 10 a mais ao valor informado para depósito (Ex: um depósito de 100 será de 110 no final)

- [ ] Todos os atributos de qualquer conta devem ser privados

- [ ] Os atributos `name` e `accountNumber` não podem ser alterados internamente ou externamente

- [ ] Criar instâncias para cada um dos tipos de conta no `app.ts` e executar os métodos possíveis

## Autor

Desafio proposto por [Nathally Souza](https://github.com/nathyts) — Bootcamp Fullstack DIO

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.