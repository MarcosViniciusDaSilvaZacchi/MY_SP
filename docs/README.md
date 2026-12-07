# Documentação do MY Service Parking

Para instalar e rodar o sistema, comece pelo [README da raiz](../README.md).

## Guias

| Documento | Para quê |
| :--- | :--- |
| [guias/testes.md](guias/testes.md) | Rodar os testes e entender o que cada arquivo cobre |
| [guias/solucao-de-problemas.md](guias/solucao-de-problemas.md) | Resolver os erros mais comuns |
| [guias/continuidade.md](guias/continuidade.md) | Saber o estado atual do projeto e por onde continuar |

## Arquitetura

| Documento | Conteúdo |
| :--- | :--- |
| [arquitetura/README.md](arquitetura/README.md) | Visão geral: serviços, camadas, comunicação e padrões de projeto |
| [arquitetura/c4/](arquitetura/c4/) | Diagramas C4 em PlantUML (contexto, contêineres, componentes, código e classes) |
| [arquitetura/relatorio-solid.md](arquitetura/relatorio-solid.md) | Relatório da refatoração SOLID (entrega da N2). Também em [PDF](arquitetura/relatorio-solid.pdf) |
| [arquitetura/plano-de-arquitetura-e-desenvolvimento.pdf](arquitetura/plano-de-arquitetura-e-desenvolvimento.pdf) | Plano original de arquitetura e desenvolvimento |

## API

| Documento | Conteúdo |
| :--- | :--- |
| [api/contratos-da-api.md](api/contratos-da-api.md) | Todas as rotas expostas pelo gateway, com requisições, respostas e erros |

## Fase 2: cancela com ESP32

A documentação da maquete fica junto do código, em [`iot/`](../iot/README.md).

| Documento | Conteúdo |
| :--- | :--- |
| [../iot/README.md](../iot/README.md) | Peças, ligações, firmware, Bluetooth, simulador e API usada pelo ESP32 |
| [../iot/docs/esquema-ligacoes.html](../iot/docs/esquema-ligacoes.html) | Esquema das ligações na protoboard (abrir no navegador) |
| [../iot/docs/ligacao-cancela-esp32.html](../iot/docs/ligacao-cancela-esp32.html) | Guia visual da ligação da cancela (abrir no navegador) |

## Apresentações da disciplina

Material das três entregas. Os roteiros registram o estado do projeto na data de cada apresentação, então alguns comandos e nomes de arquivo citados neles já mudaram.

| Entrega | Material |
| :--- | :--- |
| N1 | [roteiro](apresentacoes/n1/roteiro.md) · [apresentação em PDF](apresentacoes/n1/apresentacao.pdf) |
| N2 (SOLID) | [roteiro](apresentacoes/n2/roteiro.md) · [slides](apresentacoes/n2/slides.pptx) |
| Fase 2 (cancela) | [roteiro](apresentacoes/fase2-cancela/roteiro.md) · [slides em HTML](apresentacoes/fase2-cancela/slides.html) · [slides em PowerPoint](apresentacoes/fase2-cancela/slides.pptx) |

## Outros

- [`assets/`](assets/): logotipo do projeto.
