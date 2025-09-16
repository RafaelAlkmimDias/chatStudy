# chatStudy
A ideia desse repositório é criar uma solução de chat completa para estudar uso de llm com langgraph e langsmith, mas irá alem, apresentando front, back, comunicação com serviço e infra com docker e nginx.

- tudo dever ser comentado para poder ser usado mais tarde, inclusive com diario de bordo

## tecnologias

### front

- nextjs para a base
- linaria para css
- redux
- middleware para controle de acesso

#### futuramente

- websocket
- react sem framework para micro-frontend

### back

- python
- fastapi
- langgraph para uso dos agents
- openai para llm

#### futuramente

- websocket
- envio de email
- mensageria

### infra

- docker
- kubernets
- redis
- nginx

## etapas

1. montar hello world com docker de desenvolvimento para front e back
2. montar apis de criação de usuário/login
    - usuário só tem id, nome e email
    - login vai ser apenas email por enquanto (ideia é ser apenas para estudo)
    - se usuário não existir, pede nome e cria usuário
    - após 24 horas, o usuário deixa de existir
3. montar login e home do front
    - montar tela de login
    - montar tela de home
    - montar middleware de controle de acesso
4. montar api de usuário
    - adicionar o redis
    - api login
    - api criação
5. montar apis de chat (sem os agentes)
    - chat
    - listagem de conversa
    - recuperar conversa
    - deletar conversas
6. montar front da conversa
    - lista de conversas
    - caixa de conversa
    - baloes da conversa
7. agentes
    - router
    - agente que usa mcp
    - agente com rag
8. docker