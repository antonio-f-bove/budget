# actual-flow cron app

Files for Fly cron app running `@lunchflow/actual-flow` with Supercronic.

## Deploy

Create app:

```bash
fly apps create actual-on-fly-cron
```

Create volume:

```bash
fly volumes create actual_flow_cron_data --region ams --app actual-on-fly-cron --size 1
```

Deploy from this directory:

```bash
cd actual-flow-cron
fly deploy
fly scale count cron=1 -a actual-on-fly-cron
```

## First-time setup

Open shell in cron machine:

```bash
fly ssh console -a actual-on-fly-cron
```

Then run interactive setup once:

```bash
cd /data
actual-flow
```

That writes `/data/config.json` on mounted volume. Later cron runs use same config.

## Schedule

Edit `actual-flow-cron/crontab`.
Current schedule: `0 2 * * *` (02:00 UTC daily).

## Logs

```bash
fly logs -a actual-on-fly-cron
```
