# Solução de problemas

## `EADDRINUSE: address already in use`

Alguma porta do sistema (3000 a 3006 ou 5173) já está em uso.

- **Windows:** rode `npm start` de novo. O orquestrador encerra os processos antigos nessas portas antes de subir. Se preferir, rode `npm stop`.
- **Linux e macOS:** o orquestrador não encerra processos nesses sistemas. Descubra o processo com `lsof -i :3000` e encerre-o.

## `Cannot find module '...'`

Faltam dependências em algum serviço. O orquestrador só instala quando a pasta `node_modules` do serviço não existe, então uma instalação interrompida fica incompleta.

Apague a pasta `node_modules` do serviço com problema e rode:

```bash
npm run install:all
```

## `npm test` falha com módulo não encontrado

Os testes carregam as dependências de cada serviço. Rode `npm install` e `npm run install:all` antes do `npm test`.

## Erro ao instalar o `sqlite3`

O `sqlite3` baixa um binário pronto para a versão do Node. Em versões muito novas ou muito antigas do Node, ele tenta compilar e falha se não houver ferramentas de compilação. Use uma versão LTS do Node (20 ou 22).

## `401 Unauthorized` ou `403 Forbidden`

- **401:** o token expirou (ele dura 8 horas). Saia e entre de novo.
- **403:** a conta de operador tentou usar uma função de administrador, como Relatórios ou Usuários. Entre com `admin@myparking.com`.

## `502 Servico indisponivel`

O gateway está no ar, mas o microsserviço de destino não respondeu. Veja no terminal do `npm start` se o serviço indicado encerrou com erro.

## Voltar os bancos ao estado inicial

1. Pare o sistema com `Ctrl + C`.
2. Apague os arquivos `database_*.sqlite` de dentro de cada pasta em `services/`.
3. Rode `npm start`. As tabelas e as contas de demonstração são recriadas.

No Docker, use `docker compose down -v`.

## O ESP32 não aparece online

Veja a seção de problemas comuns em [`iot/README.md`](../../iot/README.md). Os pontos mais frequentes:

- no modo Wi-Fi, o `API_BASE` precisa do IP do computador, nunca `localhost`, e o firewall precisa liberar a porta 3000;
- no modo Bluetooth, a ponte (`npm run ponte`) precisa estar rodando;
- a chave `DEVICE_KEY` do firmware precisa ser igual à `DEVICE_API_KEY` do sistema.
