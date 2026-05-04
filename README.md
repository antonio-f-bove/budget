# Fly commands

## Actual server

```bash
fly deploy -c fly.toml
```

## actual-flow cron app

Create volume:

```bash
fly volumes create actual_flow_cron_data --region ams --app actual-on-fly-cron --size 1
```

Deploy:

```bash
fly deploy -c actual-flow-cron/fly.toml
fly scale count cron=1 -a actual-on-fly-cron
```

Open shell for first-time setup:

```bash
fly ssh console -a actual-on-fly-cron
```

Inside machine:

```bash
cd /data
actual-flow
```

## Logs

```bash
fly logs -a actual-on-fly-cron
```

## Files

- `fly.toml` — actual-server app
- `actual-flow-cron/fly.toml` — cron app
- `actual-flow-cron/crontab` — schedule
- `/data/config.json` — persisted actual-flow config on cron volume
