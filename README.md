## Default dotnet/aspnet image with headless browser pre-installed

```Dockerfile
FROM ghcr.io/hereisyourgitanton/chromium-aspnet:10.0 AS base
# default Dockerfile stuff
```

## Images available:
- `ghcr.io/hereisyourgitanton/chromium-aspnet:10.0` - `mcr.microsoft.com/dotnet/aspnet:10.0` with chrome and fonts installed