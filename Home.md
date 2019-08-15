# Survey Service

## API

### GET /survey/{id}

```code:json
{
    "id": "id",
    "name": "name",
    "description": "description",
    "questions": [
        {
            "id": "id",
            "text": "text",
            "type": "MULTIPLE_CHOICE|FREE_TEXT",
            "options": [
                {
                    "id": "id",
                    "text": "text",
                    "score": "score",
                    "isCorrectAnswer": "true|false"
                }
            ]
        }
    ]
}
```

### POST /survey/{id}/answers

```code:json

{
    "userId": "id",
    "answers": [
        {
            "text": "text",
            "questionId": "id"
        },
    ]
}
```
