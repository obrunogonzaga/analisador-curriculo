# n8n local (analisador-curriculo)

Este setup roda o n8n localmente com Postgres usando Docker Compose.

## Passos

1) Copie o arquivo de variáveis e ajuste:

```
cp .env.example .env
```

- Ajuste `GENERIC_TIMEZONE`/`TZ` conforme sua região.
- Troque `N8N_ENCRYPTION_KEY` por uma chave com 32+ caracteres. Sugestão:
  - `openssl rand -hex 24` (gera 48 caracteres hex)

2) Crie pastas locais (opcional — o Docker criará se não existirem):

```
mkdir -p n8n_data custom n8n_db
```

3) Suba os serviços:

```
docker compose up -d
# ou, dependendo da sua versão:
# docker-compose up -d
```

4) Acesse o n8n:

- URL: http://localhost:5678
- Primeiro acesso: crie o usuário admin.

## Pastas

- `n8n_data/`: dados persistentes do n8n (credenciais, workflows, etc.)
- `n8n_db/`: dados do Postgres
- `custom/`: nós/custom nodes do n8n (montado em `/home/node/.n8n/custom`)

## Comandos úteis

- Ver logs: `docker compose logs -f n8n`
- Parar: `docker compose down`
- Reset TOTAL (cuidado): `docker compose down -v && rm -rf n8n_data n8n_db`

## Notas

- `N8N_SECURE_COOKIE=false` está definido para facilitar login via HTTP local.
- Telemetria/diagnósticos foram desativados via envs para uso local.
- Caso já tenha Postgres local na porta 5432, não há conflito pois o serviço não expõe porta externamente.
