# Testes

O projeto tem duas camadas de testes. Elas nasceram da consultoria de qualidade feita na N3 da disciplina de Qualidade de Software: cada teste traz no nome o caso de teste (CT-XX) do relatório que ele cobre.

## Testes de unidade, integração e API

Usam Jest e Supertest. Não é preciso subir o sistema: os testes usam SQLite em memória e não tocam nos arquivos `database_*.sqlite`.

```bash
npm install
npm run install:all
npm test
```

O `npm install` instala o Jest na raiz. O `npm run install:all` instala as dependências de cada serviço, que os testes carregam. Os dois só são necessários na primeira vez.

| Arquivo | O que verifica |
| :--- | :--- |
| `services/estacionamento-service/tests/ValidadorPlaca.test.js` | Placas válidas e inválidas (CT-04) |
| `services/estacionamento-service/tests/EstacionamentoService.test.js` | Entrada (CT-01 a CT-04), carro, moto e caminhão, mensalista, trava da cancela (CT-09, CT-12) e carência |
| `services/estacionamento-service/tests/api.test.js` | Rotas HTTP de entrada, busca por id e saída |
| `services/pagamento-service/tests/TarifaPorPorte.test.js` | Tarifa de carro e moto nos valores de limite (CT-05, CT-11) e entradas inválidas (CT-06) |
| `services/pagamento-service/tests/PagamentoService.test.js` | Valor calculado no servidor, troco (CT-07, CT-08), valor adulterado (CT-10), PIX pendente (CT-12) e tolerância de 15 minutos após o pagamento |
| `services/pagamento-service/tests/api.test.js` | Rotas HTTP de cálculo e pagamento |
| `services/mensalista-service/tests/MensalistaService.test.js` | Validação de CPF, de placa e placa duplicada |
| `services/vaga-service/tests/CompatibilidadeVaga.test.js` | Compatibilidade entre carro ou moto e os tipos de vaga; caminhão recusado |
| `services/dispositivos-service/tests/*.test.js` | Sync do ESP32, fila de comandos (entrega, reenvio, expiração, duplicidade), eventos dos sensores e chave do dispositivo |
| `tests/gateway-dispositivo.test.js` | No gateway, a chave do ESP32 só vale para sync e eventos; o resto exige JWT |
| `tests/persistencia.test.js` | Os dados continuam gravados depois de reabrir o banco (CT-13) |

A configuração do Jest fica no `package.json` da raiz. Ele procura testes em `services/*/tests/` e em `tests/`.

## Testes ponta a ponta

Executam o fluxo completo pelo API Gateway, como o front-end faz. Precisam do sistema rodando.

```bash
npm start
```

Em outro terminal:

```bash
npm run test:e2e
```

Esse comando cobre os casos CT-01 a CT-12. Para o CT-13 (os dados sobrevivem ao reinício), pare o sistema com `Ctrl + C`, rode `npm start` de novo e execute:

```bash
node tests/e2e/fluxo-completo.js --apos-reinicio
```

Os casos de saída e pagamento (CT-07 a CT-10) usam o veículo de exemplo `ABC1D23`, que o sistema cria com entrada antiga quando os bancos são novos. Para repetir esses casos, apague os arquivos `database_*.sqlite` antes do `npm start`.

### Fluxo da cancela

```bash
npm run test:e2e:iot
```

O teste sobe o simulador do ESP32 e percorre detecção do veículo, abertura e fechamento da cancela.

## Correções feitas a partir da N3

| Bug | Problema | Correção |
| :--- | :--- | :--- |
| BUG-01 (Crítico) | O pagamento aceitava o valor enviado na requisição: um carro com 47 min saiu pagando R$ 0,01 | O valor é calculado só no `pagamento-service`, com a movimentação buscada no `estacionamento-service`; o PIX sempre nasce pendente |
| BUG-02 (Alto) | Tarifa de R$ 8,00/h, diferente da prometida, e sem diferença entre carro e moto | Tarifa por porte (R$ 10,00 + R$ 5,00/h, moto 0,5×); a entrada registra o tipo de veículo |
| BUG-03 (Médio) | Permanência negativa ou em texto virava R$ 0,00 | Recusada com `400` |
| BUG-04 (Médio) | O back-end aceitava qualquer placa | Validação dos padrões antigo e Mercosul no back-end |
| BUG-05 (Crítico) | Todos os dados sumiam ao reiniciar (repositórios em memória) | Os serviços gravam em SQLite via Sequelize |
| — | CPF com 10 ou 12 dígitos era aceito sem validação | Qualquer CPF inválido é recusado |
| — | O cliente pagava e podia ficar horas sem cobrança da diferença | Tolerância de 15 min após o pagamento; depois disso, pagamento complementar |
| — | O cadastro de mensalista aceitava qualquer placa | Mesma validação de placa da entrada |
| — | O `vaga-service` tinha regras de vaga de caminhão, tipo que não existe no mapa | Compatibilidade refeita para carro e moto nos tipos COMUM, PCD, IDOSO, GESTANTE e ELETRICO |
