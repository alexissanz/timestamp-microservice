# Timestamp Microservice

> Estado: ambiente de desenvolvimento configurado; implementação do desafio em curso.

Projecto de aprendizagem de desenvolvimento back-end e APIs REST, baseado no [boilerplate oficial do freeCodeCamp](https://github.com/freeCodeCamp/boilerplate-project-timestamp). O objectivo é construir um serviço que converta datas em timestamps Unix (milissegundos) e representações UTC.

## Tecnologias

- Node.js 22 e npm
- Express 4
- CORS

## Instalação e execução

```bash
git clone https://github.com/alexissanz/timestamp-microservice.git
cd timestamp-microservice
npm ci
npm start
```

O servidor utiliza a porta `3000` por omissão. Para utilizar outra porta:

```bash
PORT=8080 npm start
```

## Teste local

| Método | Rota | Estado |
| --- | --- | --- |
| GET | `/` | Página inicial disponível |
| GET | `/api/hello` | Endpoint de exemplo disponível |
| GET | `/api/:date?` | Implementação pendente |

```bash
curl http://localhost:3000/api/hello
```

Resposta do endpoint de exemplo:

```json
{"greeting":"hello API"}
```

## Estrutura

```text
timestamp-microservice/
├── index.js           # Entrada e configuração do servidor
├── package.json       # Dependências e comandos
├── package-lock.json  # Versões fixadas das dependências
├── sample.env         # Configuração de exemplo
├── public/            # Estilos estáticos
└── views/             # Interface HTML
```

## Progresso

- [x] Código inicial oficial e dependências configurados
- [x] Servidor e endpoint de exemplo testados localmente
- [ ] Implementar o tratamento de datas e os formatos de resposta exigidos
- [ ] Validar casos de datas inválidas e parâmetros vazios
- [ ] Publicar a aplicação e executar os testes do freeCodeCamp

## Referências

- [Enunciado do desafio](https://www.freecodecamp.org/portuguese/learn/back-end-development-and-apis/back-end-development-and-apis-projects/timestamp-microservice)
- [Repositório original](https://github.com/freeCodeCamp/boilerplate-project-timestamp)

O código inicial é atribuído ao freeCodeCamp. Este repositório documenta a preparação do ambiente e o desenvolvimento do projecto; não representa um desafio concluído.
