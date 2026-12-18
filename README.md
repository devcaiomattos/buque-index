# Buquê de tulipas

Animação de um buquê de tulipas em grade de pixels (canvas), com painel de código e contagem regressiva. Site estático, sem dependências.

## Rodar localmente

```bash
python3 server.py        # abre http://localhost:8000
python3 server.py 3000   # outra porta
```

## Deploy no Vercel

1. Suba esta pasta para um repositório no GitHub.
2. No Vercel: **Add New → Project** e importe o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory em branco. Deploy.

Dica: `?t=9` na URL congela a animação no segundo 9 (útil para prints).
