# Replace stock YouTube

Disable the Samsung YouTube app with Vetro's quick group (reversible):

```bash
curl -s -X POST http://<TV_IP>:8099/quick -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' \
  -d '{"id":"app-youtube","off":true}'
# verify: GET /apps?refresh=1 -> 9Ur5IzDKqV.TizenYouTube disabled=true
```

Then put `TizenTube` (or its app id `xvvl3S1TT1.TizenTubeStandalone`) on your launcher (see the sibling CleanFrame guide: https://github.com/jackpott-tech/samsung-freestyle-cleanframe).
