# API de proteção com IA

    Visitante -> proxy (porta 3000) -> seu site (porta 4000)
                    |-> IA em Python (porta 8000)
                    |-> painel (porta 3001)

## Como rodar no Windows

Precisa do Node.js 22+ e do Python 3.10+. Abra 4 terminais na pasta do projeto.

Terminal 1, site de teste:

    node site-teste/server.js

Terminal 2, IA:

    cd ia
    py -m pip install -r requirements.txt
    py -m uvicorn app:app --port 8000

Terminal 3, proteção:

    cd proxy
    npm install
    npm start

Terminal 4, ataques simulados:

    node simular-ataques.js

Abra http://localhost:3001 para ver o painel.

Depois do teste, seu IP fica bloqueado por 10 minutos. Para liberar, reinicie o terminal 3.

## Onde mexer

| Arquivo | O que faz |
|---|---|
| proxy/server.js | recebe, decide e repassa |
| proxy/regras.js | padrões de ataque e pontos |
| proxy/limites.js | limite de requisições e força bruta |
| proxy/registro.js | memória e MySQL |
| ia/app.py | detecção de comportamento incomum |

Pontos: 70 ou mais bloqueia, de 30 a 69 gera alerta. A IA soma 30, então não bloqueia sozinha.

## Limites desta versão

É um projeto de estudo e ponto de partida, não está pronto para proteger uma empresa.

- As regras são simples: dá para contorná-las e podem bloquear textos legítimos.
- A IA foi treinada com dados inventados.
- Bloqueios e painel ficam em memória e somem ao reiniciar.
- Sem HTTPS, WebSocket ou streaming; corpo limitado a 1 MB.
- O IP usado é o da conexão direta. Atrás de Cloudflare ou Nginx, todos pareceriam o mesmo IP.
- O site real não pode ficar acessível direto, senão a proteção é contornada.
- Em um site real, comece com MODO=observacao.
