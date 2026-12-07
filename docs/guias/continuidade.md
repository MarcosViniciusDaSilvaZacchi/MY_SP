# Continuidade do projeto

Este documento é para quem vai levar o projeto adiante. Ele resume o que está pronto, o que é simulado e o que vale resolver primeiro.

## O que está pronto

- Operação completa do pátio pela web: entrada, saída, vagas, mensalistas, relatórios e usuários.
- Cobrança calculada no servidor, com carência, tarifa por porte e tolerância após o pagamento.
- Persistência em SQLite, um banco por serviço.
- Automação da cancela com ESP32, por Wi-Fi, Bluetooth ou USB, e um simulador para trabalhar sem hardware.
- 135 testes automatizados (`npm test`) e dois roteiros ponta a ponta.
- Execução local com um comando (`npm start`) e com Docker (`docker compose up --build`).

## O que é simulado

| Item | Como está hoje |
| :--- | :--- |
| PIX | O QR Code é um BR Code válido, mas o sistema não consulta banco nenhum: o operador confirma o recebimento na tela |
| Cartão | O número é validado e o sistema gera NSU e código de autorização fictícios. Não há integração com adquirente |
| Leitura de placa | O operador digita a placa. Os sensores só detectam a presença do veículo |

## Configuração que precisa de atenção antes de um uso real

Os valores abaixo têm padrões fixos no código para facilitar a demonstração. Em qualquer uso fora da sala de aula, defina-os por variável de ambiente.

| Variável | Onde é usada | Padrão atual |
| :--- | :--- | :--- |
| `JWT_SECRET` | `gateway` e `auth-service` (precisa ser igual nos dois) | Valor fixo em `scripts/iniciar.js` e no `docker-compose.yml` |
| `DEVICE_API_KEY` | `gateway`, `dispositivos-service` e firmware | `my-parking-esp32-key` |
| `PIX_CHAVE`, `PIX_BENEFICIARIO`, `PIX_CIDADE` | `pagamento-service` | Chave e nome de um dos autores, fixos em `scripts/iniciar.js` e em `PaymentProcessors.js` |
| Contas `admin` e `operador` | `auth-service` | Senhas de demonstração criadas na primeira execução |

O `scripts/iniciar.js` passa essas variáveis para cada serviço e elas têm prioridade sobre os arquivos `.env`. Para mudar um valor na execução local, altere o bloco `env` do serviço nesse arquivo.

## Limitações conhecidas

- **Código repetido entre serviços.** O arquivo `src/infra/SqliteDocumentStore.js` é idêntico nos seis serviços, e o `ValidadorPlaca.js` é idêntico no `estacionamento-service` e no `mensalista-service`. Uma correção em um precisa ser repetida nos outros.
- **Comunicação síncrona.** Os serviços se chamam por HTTP. Se o `pagamento-service` cair, a saída de veículos avulsos fica bloqueada.
- **Estado do dispositivo em memória.** O `dispositivos-service` grava o histórico de eventos no SQLite, mas o estado do ESP32 e a fila de comandos ficam em memória e se perdem ao reiniciar.
- **SQLite.** Serve para um pátio e uma máquina. Não atende a várias instâncias do mesmo serviço.
- **Sem `package-lock.json`.** O arquivo está no `.gitignore`, então cada instalação pode trazer versões diferentes das dependências.
- **Sem integração contínua.** Os testes só rodam na máquina de quem desenvolve.
- **Scripts de apoio voltados ao Windows.** O `npm stop` e a liberação automática de portas só funcionam no Windows. O `npm start` funciona nos três sistemas.
- **Parte da documentação de arquitetura é anterior à Fase 2.** Os diagramas de contexto e de contêineres já mostram o ESP32 e o `dispositivos-service`. Os diagramas de componentes, de código e de classes e o relatório SOLID são das entregas N1 e N2 e não mostram.

## Sugestões de próximos passos

Em ordem de custo e retorno:

1. Versionar o `package-lock.json` e criar um fluxo de integração contínua que rode o `npm test` a cada envio.
2. Tirar do código os padrões de `JWT_SECRET`, `DEVICE_API_KEY` e PIX, e fazer o serviço recusar a inicialização sem eles fora do modo de desenvolvimento.
3. Mover o `SqliteDocumentStore` e o `ValidadorPlaca` para um pacote compartilhado.
4. Persistir a fila de comandos do `dispositivos-service`.
5. Atualizar os diagramas C4 de componentes e de código com a Fase 2.
6. Trocar o SQLite por PostgreSQL. Os repositórios já seguem um contrato, então a troca fica restrita à pasta `repositories/` e à `infra/` de cada serviço.
7. Integrar um provedor de PIX real, com confirmação automática por webhook.
8. Ler a placa por câmera na entrada, no lugar da digitação.

## Onde mexer para cada tipo de mudança

| Quero... | Vá para |
| :--- | :--- |
| Mudar a tarifa | `services/pagamento-service/src/domain/strategies/TarifaStrategy.js` |
| Criar uma forma de pagamento | `services/pagamento-service/src/domain/strategies/PaymentProcessors.js` |
| Criar um tipo de vaga ou de veículo | `services/vaga-service/src/domain/` e `services/estacionamento-service/src/domain/` |
| Criar uma rota | `src/routes/` do serviço e, se for um caminho novo, `gateway/src/routes/index.js` |
| Criar uma tela | `frontend/src/views/` e `frontend/src/router/index.js` |
| Mudar o comportamento da cancela | `iot/esp32-cancela/esp32-cancela.ino` e `iot/simulador/simulador-esp32.js` (os dois seguem a mesma lógica) |
| Criar um microsserviço | Copie a estrutura de um serviço existente e registre-o em `scripts/iniciar.js`, `docker-compose.yml` e `gateway/src/routes/index.js` |

## Como contribuir

```bash
git checkout main
git pull
git checkout -b feature/minha-melhoria
```

Faça commits pequenos, com mensagens no formato `tipo: descrição` (`feat`, `fix`, `docs`, `refactor`, `test`). Rode `npm test` antes de enviar e abra um pull request para a `main`.
