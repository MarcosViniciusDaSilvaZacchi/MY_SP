<div align="center">
  <img src="./docs/assets/logo.jpg" alt="Logo do MY Parking" width="200" />

  # MY Service Parking

  **Sistema web de controle de estacionamento em microsserviços, com automação da cancela por ESP32.**

  Trabalho final da disciplina de Projeto e Arquitetura de Software (2026/2).
</div>

---

## Sumário

1. [O que é](#o-que-é)
2. [Como rodar](#como-rodar)
3. [Como usar](#como-usar)
4. [Comandos](#comandos)
5. [Arquitetura em resumo](#arquitetura-em-resumo)
6. [Estrutura do repositório](#estrutura-do-repositório)
7. [Documentação](#documentação)
8. [Autores](#autores)

---

## O que é

O MY Service Parking controla a operação de um estacionamento: entrada e saída de veículos, mapa de vagas, mensalistas, cobrança e relatórios. Na Fase 2, o sistema passou a comandar uma cancela real (maquete com ESP32, servo e dois sensores ultrassônicos).

| Módulo | O que faz |
| :--- | :--- |
| **Entrada** | Registra o veículo pela placa (padrão antigo e Mercosul), identifica mensalistas e emite o ticket em PDF |
| **Saída** | Calcula a tarifa no servidor, recebe por PIX (QR Code), cartão ou dinheiro e emite o recibo em PDF |
| **Vagas** | Mapa do pátio, criação em lote e troca de status |
| **Mensalistas** | Cadastro de contratos, com validação de CPF e placa |
| **Relatórios** | Faturamento por período, com exportação em PDF e Excel (só administrador) |
| **Usuários** | Cadastro de operadores e administradores (só administrador) |
| **Automação** | Estado do ESP32, leitura dos sensores, comando manual da cancela e histórico de eventos |

Regras de cobrança: R$ 10,00 na primeira hora e R$ 5,00 por hora ou fração adicional; moto paga metade; até 10 minutos não há cobrança. Depois de pagar, o cliente tem 15 minutos para sair. Passado esse prazo, o sistema cobra só a diferença.

---

## Como rodar

### Pré-requisitos

- [Node.js](https://nodejs.org/) 20 LTS ou mais novo (o projeto foi testado com o Node 22)
- [Git](https://git-scm.com/)

### Passo a passo

```bash
git clone https://github.com/MarcosViniciusDaSilvaZacchi/MY_SP.git
cd MY_SP
npm install
npm start
```

O `npm start` roda o orquestrador [`scripts/iniciar.js`](scripts/iniciar.js), que:

1. cria o arquivo `.env` de cada serviço a partir do `.env.example`, se ainda não existir;
2. instala as dependências dos serviços que ainda não têm `node_modules` (a primeira execução demora alguns minutos);
3. no Windows, encerra processos antigos que estejam ocupando as portas do sistema;
4. sobe os 6 microsserviços, o API Gateway e o front-end no mesmo terminal, com os logs de cada um identificados por cor.

Para parar tudo, pressione `Ctrl + C`.

No Windows também dá para iniciar com dois cliques em `scripts/iniciar.bat`.

### Endereços

| O quê | Endereço |
| :--- | :--- |
| Aplicação web | http://localhost:5173 |
| API Gateway | http://localhost:3000/api |
| Verificação do gateway | http://localhost:3000/health |

### Com Docker (opcional)

```bash
docker compose up --build
```

Nesse modo a aplicação web fica em http://localhost (porta 80). Os bancos ficam em volumes nomeados e sobrevivem a `docker compose down`. Para apagar os dados, use `docker compose down -v`.

---

## Como usar

### Contas de demonstração

O sistema cria duas contas na primeira execução. A tela de login tem botões que preenchem esses dados.

| Perfil | E-mail | Senha | Acesso |
| :--- | :--- | :--- | :--- |
| Administrador | `admin@myparking.com` | `admin123` | Tudo, incluindo Relatórios e Usuários |
| Operador | `operador@myparking.com` | `op123` | Operação do pátio |

### Roteiro rápido

1. Entre com uma das contas acima.
2. Em **Vagas**, confira o mapa do pátio (o administrador pode criar vagas).
3. Em **Entrada**, digite uma placa (por exemplo `BRA2E19`), escolha carro ou moto e registre.
4. Em **Saída**, busque a placa, escolha a forma de pagamento e conclua. Um veículo avulso só sai com pagamento confirmado.
5. Em **Relatórios** (administrador), filtre o período e exporte em PDF ou Excel.

### Cancela sem hardware

Com o sistema rodando, abra outro terminal:

```bash
npm run simulador
```

O simulador faz o papel do ESP32. A tecla `e` põe ou tira um carro do sensor de entrada e a tecla `s` faz o mesmo no sensor de saída. Acompanhe pela tela **Automação**. A montagem da maquete, o firmware e a conexão por Bluetooth estão em [`iot/README.md`](iot/README.md).

---

## Comandos

Todos rodam na raiz do repositório.

| Comando | O que faz |
| :--- | :--- |
| `npm start` | Sobe o sistema inteiro em um terminal |
| `npm run install:all` | Só instala as dependências e cria os `.env`, sem subir nada |
| `npm stop` | Encerra os processos nas portas do sistema (Windows) |
| `npm test` | Testes de unidade, integração e API (não precisa do sistema rodando) |
| `npm run test:e2e` | Teste ponta a ponta pelo gateway (precisa do sistema rodando) |
| `npm run test:e2e:iot` | Teste ponta a ponta do fluxo da cancela (precisa do sistema rodando) |
| `npm run simulador` | Simulador do ESP32 no terminal |
| `npm run ponte:instalar` | Instala a dependência da ponte serial (uma vez) |
| `npm run ponte` | Ponte entre o ESP32 (Bluetooth ou USB) e a API |

---

## Arquitetura em resumo

O front-end conversa só com o API Gateway. O gateway valida o token JWT e encaminha cada rota para o microsserviço responsável. Cada microsserviço tem o próprio banco SQLite.

```mermaid
flowchart TB
    Usuario["Operador / Administrador"]
    ESP32["ESP32 da cancela<br/>(ou simulador)"]

    SPA["Front-end<br/>Vue 3 + Vite · :5173"]
    GW["API Gateway<br/>Express · :3000"]

    Auth["auth-service<br/>:3001"]
    Estac["estacionamento-service<br/>:3002"]
    Mensal["mensalista-service<br/>:3003"]
    Pag["pagamento-service<br/>:3004"]
    Vaga["vaga-service<br/>:3005"]
    Disp["dispositivos-service<br/>:3006"]

    Usuario --> SPA
    SPA -->|"REST + JWT"| GW
    ESP32 -->|"REST + X-Device-Key"| GW

    GW --> Auth
    GW --> Estac
    GW --> Mensal
    GW --> Pag
    GW --> Vaga
    GW --> Disp

    Estac -.->|"consulta mensalista"| Mensal
    Estac -.->|"consulta pagamento"| Pag
    Estac -.->|"manda abrir a cancela"| Disp
    Pag -.->|"busca a movimentação"| Estac
```

| Serviço | Porta | Responsabilidade |
| :--- | :---: | :--- |
| `frontend` | 5173 | Interface web (Vue 3, Pinia, Vue Router) |
| `gateway` | 3000 | Ponto único de entrada, validação do JWT e roteamento |
| `auth-service` | 3001 | Login, usuários e emissão do token |
| `estacionamento-service` | 3002 | Entradas, saídas, movimentações e relatórios |
| `mensalista-service` | 3003 | Contratos de mensalistas |
| `pagamento-service` | 3004 | Cálculo de tarifa e pagamentos |
| `vaga-service` | 3005 | Vagas e ocupação do pátio |
| `dispositivos-service` | 3006 | Fila de comandos e eventos do ESP32 |

Os detalhes (camadas internas, padrões de projeto, diagramas C4 e SOLID) estão em [`docs/arquitetura/`](docs/arquitetura/README.md).

---

## Estrutura do repositório

```text
MY_SP/
├── frontend/                 Aplicação web (Vue 3 + Vite)
├── gateway/                  API Gateway
├── services/                 Microsserviços, um por pasta
│   ├── auth-service/
│   ├── estacionamento-service/
│   ├── mensalista-service/
│   ├── pagamento-service/
│   ├── vaga-service/
│   └── dispositivos-service/
├── iot/                      Fase 2: firmware do ESP32, ponte serial e simulador
├── tests/                    Testes que cruzam serviços e testes ponta a ponta
├── scripts/                  Scripts para iniciar e parar o sistema
├── docs/                     Documentação, diagramas e apresentações
├── docker-compose.yml        Execução com Docker
└── package.json              Comandos da raiz e configuração do Jest
```

Todos os microsserviços seguem a mesma organização interna:

```text
services/<nome>-service/
├── src/
│   ├── app.js                Inicialização do Express
│   ├── routes/               Rotas e montagem das dependências
│   ├── controllers/          Camada HTTP
│   ├── services/             Casos de uso
│   ├── domain/               Entidades, enums, regras e strategies
│   ├── repositories/         Contratos e implementações de persistência
│   ├── clients/              Chamadas a outros serviços (quando há)
│   └── infra/                Conexão com o SQLite
├── tests/                    Testes do serviço
├── .env.example
├── Dockerfile
└── package.json
```

---

## Documentação

| Documento | Conteúdo |
| :--- | :--- |
| [`docs/README.md`](docs/README.md) | Índice de toda a documentação |
| [`docs/arquitetura/README.md`](docs/arquitetura/README.md) | Arquitetura, camadas, padrões de projeto e diagramas C4 |
| [`docs/api/contratos-da-api.md`](docs/api/contratos-da-api.md) | Rotas da API, com exemplos de requisição e resposta |
| [`docs/guias/testes.md`](docs/guias/testes.md) | Como rodar os testes e o que cada um cobre |
| [`docs/guias/solucao-de-problemas.md`](docs/guias/solucao-de-problemas.md) | Erros comuns e como resolver |
| [`docs/guias/continuidade.md`](docs/guias/continuidade.md) | Estado atual, limitações conhecidas e próximos passos |
| [`iot/README.md`](iot/README.md) | Maquete da cancela: peças, ligações, firmware, Bluetooth e simulador |

---

## Autores

- Marcos Vinícius da Silva Zacchi
- Yan Carlos Farias
