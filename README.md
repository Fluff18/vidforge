# vidforge

A video tool with a Python backend, a web front end and notebooks for experiments.

## Run

```bash
make setup    # backend, tribe and frontend dependencies
make dev      # run everything
make lint
make format
```

Copy `frontend/.env.local.example` to `frontend/.env.local` and fill it in. Never commit the filled-in file.

## Layout

- `backend/`: the API
- `frontend/`: the web app
- `notebooks/`: experiments
