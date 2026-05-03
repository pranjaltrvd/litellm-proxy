# LiteLLM Proxy

LiteLLM proxy deployment for routing Cursor (and other tools) through a unified LLM gateway.

## Setup

### Local

```bash
cp .env.example .env
# Fill in your API keys in .env
docker compose up -d
```

Proxy runs at `http://localhost:4000`. Dashboard at `http://localhost:4000/ui`.

### Cursor Integration

Set in Cursor → Settings → Models:
- **Base URL**: `https://<your-railway-url>/cursor`
- **API Key**: value of `LITELLM_MASTER_KEY`

## Adding Models

Edit `config.yaml` and redeploy. Environment variables for API keys are set in Railway dashboard.
