# API-TENIS

Sistema para acompanhar partidas de tênis: marca os pontos, registra o comportamento do atleta e mostra gráficos da partida. É uma demonstração, com o desenvolvimento em pausa.

<img src="docs/placar.webp" alt="Placar de uma partida com jogadoras de exemplo" width="100%">

[Abrir a demonstração](https://api-tenis-kg79.onrender.com/) (a primeira abertura demora alguns segundos)

## O que ele faz

- Placar em tempo real, com melhor de 3 ou de 5 sets, tiebreak e super tiebreak.
- Registro do comportamento do atleta em cada ponto, na virada de lado e no fim do set.
- Registro de pedidos de arbitragem.
- Opção de desfazer o último ponto.
- Histórico de partidas, com gráficos.

## Tecnologias

Node.js, Express e MongoDB no servidor. HTML, CSS, JavaScript, Bootstrap e D3.js nas telas.

## Como rodar

Você precisa do Node.js e do MongoDB.

```bash
git clone https://github.com/LucasS059/API-TENIS.git
cd API-TENIS/backend
npm install
npm start
```

O sistema abre em `http://localhost:3000`. Para usar outro banco ou outra porta, crie um `.env` na pasta `backend`:

```
MONGODB_URI=mongodb://localhost/tennis
PORT=3000
```

## Rotas

| Rota | O que faz |
| --- | --- |
| `POST /api/partida` | Cria uma partida |
| `GET /api/partida/:id` | Busca uma partida |
| `DELETE /api/partida/:id` | Exclui uma partida |
| `GET /api/partidas-list` | Lista as partidas |
| `POST /api/partida/:id/ponto` | Registra um ponto |
| `POST /api/partida/:id/undo` | Desfaz o último ponto |
| `POST /api/partida/:id/arbitragem` | Registra um pedido de arbitragem |
| `POST /api/partida/:partidaId/set/:setId/comportamento` | Salva o comportamento no fim do set |
| `POST /api/partida/:partidaId/set/:setId/game/:gameId/changeover` | Salva o comportamento na virada de lado |
