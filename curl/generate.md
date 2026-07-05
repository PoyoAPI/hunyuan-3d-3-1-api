# Hunyuan 3D 3.1 API cURL Quickstart

Submit a backend-safe async generation task. Keep `POYO_API_KEY` out of browser code.

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"

curl https://api.poyo.ai/api/generate/submit \
  -H "Authorization: Bearer $POYO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "hunyuan-3d/v3.1/pro/text-to-3d",
  "input": {
    "prompt": "A compact translucent desk speaker prototype with rounded corners, visible internal acoustic parts, clean product design, game-ready object.",
    "generate_type": "Normal",
    "enable_pbr": true,
    "face_count": 30000
  }
}'
```

The submit response includes `data.task_id`. Store that value, then poll while testing:

```bash
curl https://api.poyo.ai/api/generate/status/TASK_ID_FROM_SUBMIT \
  -H "Authorization: Bearer $POYO_API_KEY"
```

For production, pass `callback_url` in the submit payload and handle webhooks on your server.

Model page: https://poyo.ai/models/hunyuan-3d-3-1
