# API

## Produtos

### Obter todos os produtos disponíveis

**GET /products**

```json
[
    {
        "id": 1,
        "name": "Apple",
        "price": 10.3,
        "available": 10
    },
    {
        "id": 2,
        "name": "Banana",
        "price": 5.3,
        "available": 3
    }
]
```

### Obter informações de um único produto

**GET /products/{id}**

```json
{
    "id": 1,
    "name": "Apple",
    "price": 10.3,
    "available": 10
}
```

## Cupons de desconto

