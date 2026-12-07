# Arquitetura

Este documento descreve como o MY Service Parking está montado hoje. O histórico das decisões está no [plano original](plano-de-arquitetura-e-desenvolvimento.pdf) e no [relatório SOLID](relatorio-solid.md).

## Visão geral

O sistema tem três partes:

1. **Front-end**: uma aplicação de página única em Vue 3, que fala só com o API Gateway.
2. **Back-end**: um API Gateway e seis microsserviços em Node.js com Express.
3. **Dispositivo**: um ESP32 que controla a cancela e também fala só com o API Gateway.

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

## API Gateway

O gateway (`gateway/`) é o único ponto de entrada. Todas as rotas ficam sob o prefixo `/api`.

| Rota no gateway | Encaminha para | Proteção |
| :--- | :--- | :--- |
| `/api/auth` | `auth-service` | Sem validação de JWT no gateway (o login precisa ser público) |
| `/api/entradas`, `/api/saidas`, `/api/movimentacoes`, `/api/relatorios` | `estacionamento-service` | JWT |
| `/api/mensalistas` | `mensalista-service` | JWT |
| `/api/pagamentos` | `pagamento-service` | JWT |
| `/api/vagas` | `vaga-service` | JWT |
| `/api/dispositivos` | `dispositivos-service` | JWT para as telas; `X-Device-Key` para o ESP32, e só nas rotas de sync e eventos |

O gateway não lê o corpo das requisições: ele repassa o corpo ao serviço de destino. As rotas estão em [`gateway/src/routes/index.js`](../../gateway/src/routes/index.js) e os contratos completos em [`../api/contratos-da-api.md`](../api/contratos-da-api.md).

## Microsserviços

Cada serviço tem o próprio banco SQLite e não acessa o banco dos outros. Quando um serviço precisa de um dado de outro, ele faz uma chamada HTTP por um cliente em `src/clients/`.

| Serviço | Porta | Banco | Chama |
| :--- | :---: | :--- | :--- |
| `auth-service` | 3001 | `database_auth.sqlite` | — |
| `estacionamento-service` | 3002 | `database_estacionamento.sqlite` | mensalista, pagamento, dispositivos |
| `mensalista-service` | 3003 | `database_mensalista.sqlite` | — |
| `pagamento-service` | 3004 | `database_pagamento.sqlite` | estacionamento |
| `vaga-service` | 3005 | `database_vaga.sqlite` | — |
| `dispositivos-service` | 3006 | `database_dispositivos.sqlite` (só o histórico de eventos) | — |

Os arquivos `.sqlite` são criados na pasta de cada serviço na primeira execução e estão no `.gitignore`. No Docker, o caminho vem da variável `DB_STORAGE`.

### Camadas de um serviço

```text
routes  →  controllers  →  services  →  domain
                              │
                              ├──→  repositories  →  infra (SQLite)
                              └──→  clients (outros serviços)
```

| Pasta | Papel |
| :--- | :--- |
| `routes/` | Declara as rotas e monta as dependências: cria repositórios, clientes, serviços e controllers |
| `controllers/` | Lê a requisição, chama o caso de uso e devolve o status HTTP |
| `services/` | Casos de uso. Não conhecem o Express |
| `domain/` | Entidades, enums, validadores e strategies. Não dependem de framework |
| `repositories/` | Contrato de persistência e suas implementações (SQLite e em memória) |
| `clients/` | Chamadas HTTP a outros serviços, com tempo limite |
| `infra/` | Conexão com o SQLite via Sequelize |

As dependências entram pelo construtor. Por isso os testes trocam o repositório SQLite por um em memória e os clientes HTTP por dublês.

## Padrões de projeto

| Padrão | Onde | Para quê |
| :--- | :--- | :--- |
| Strategy | `pagamento-service/src/domain/strategies/TarifaStrategy.js` | Regras de tarifa (padrão, diferenciada, noturna, por porte) trocáveis no `TarifaEngine` |
| Strategy + Factory | `pagamento-service/src/domain/strategies/PaymentProcessors.js` | Um processador por forma de pagamento (dinheiro, cartão, PIX) |
| Strategy | `estacionamento-service/src/domain/strategies/RegrasAcesso.js` | Regras de acesso de mensalista e de rotativo |
| Strategy | `vaga-service/src/domain/strategies/CompatibilidadeVagaStrategy.js` | Compatibilidade entre tipo de veículo e tipo de vaga |
| Repository | `src/repositories/` de todos os serviços | Separa a regra de negócio do armazenamento |
| Injeção de dependência | `src/routes/` de todos os serviços | Monta os objetos em um só lugar |

A análise completa, princípio por princípio, está no [relatório SOLID](relatorio-solid.md). Esse relatório é da entrega N2: depois dele os repositórios passaram de memória para SQLite e entrou o `dispositivos-service`.

## Fluxos principais

### Entrada

1. O operador registra a placa e o tipo de veículo.
2. O `estacionamento-service` valida a placa e consulta o `mensalista-service`.
3. A movimentação é gravada e o serviço pede ao `dispositivos-service` que abra a cancela.

### Saída

1. O `pagamento-service` busca a movimentação no `estacionamento-service` e calcula o valor. O valor enviado pelo cliente é ignorado.
2. O operador recebe o pagamento. O PIX nasce pendente e precisa ser confirmado.
3. O `estacionamento-service` consulta o `pagamento-service`. Sem pagamento confirmado, um veículo avulso não sai.
4. Com a saída registrada, o serviço pede a abertura da cancela.

### Cancela

O ESP32 sempre inicia a conversa. A cada 500 ms ele envia o estado dos sensores ao `dispositivos-service` (rota de sync) e recebe, na resposta, o próximo comando da fila. Os detalhes estão em [`iot/README.md`](../../iot/README.md).

## Diagramas C4

Os diagramas estão em PlantUML na pasta [`c4/`](c4/):

| Arquivo | Nível |
| :--- | :--- |
| [`c4-contexto.puml`](c4/c4-contexto.puml) | 1: Contexto |
| [`c4-conteineres.puml`](c4/c4-conteineres.puml) | 2: Contêineres |
| [`c4-componentes.puml`](c4/c4-componentes.puml) | 3: Componentes |
| [`c4-codigo.puml`](c4/c4-codigo.puml) | 4: Código (classes SOLID) |
| [`c4-classes.puml`](c4/c4-classes.puml) | Diagrama de classes |

Para visualizar no VS Code, instale a extensão **PlantUML** e pressione `Alt + D` com o arquivo aberto. O repositório já traz em `.vscode/settings.json` a configuração que renderiza pelo servidor público do PlantUML, sem instalar o Java.
