Welcome to the nanou-server wiki!

# API

### GET /social/status/
```
{
    "token": [auth_token]
}
```
or redirect to `/social/login-providers/`

### GET /social/login-providers/
```
{
    "data": {
        [provider-name]: [url],
    }
}
```

### GET /api/next/
```
{
    "data": [{
        "types": "videos",
        "attributes": {
            "name": [name],
            "url": [url]
        }
    }]
}
```

### POST /api/watch/
```
{
    "data": {
        "type": "videos",
        "id": [video_id]
    }
}
```

### GET /api/preferences/
```
{
    "data": [{
        "type": "preferences",
        "id": [category_id],
        "attributes": {
            "name": [category_name]
            "weight": [weight]
        }
    }]
}
```

### POST /api/preferences/
```
{
    "data": {
        "type": "preferences",
        "attributes": {
            "updates": [{
                "type": "preferences",
                "id": [category_id],
                attributes: {
                    "weight": [weight]
                }
            }]
        }
    }
}
```

## post mvp
- watch_history
- analytics
- next_videos
    - return width weight
    - params for more videos (offline mode)
