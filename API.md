# Endpoints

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

### Obter todos os produtos ordenados por um critério

**GET /products?sort={criterion}**

### Registrar produto
**POST /products**


## Cupons de desconto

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

### Obter cupons de desconto

**GET /vouchers**

```json
[
    {
        "id": 1,
        "type": "shipping",
        "code": "#FRETEGRATIS",
        "amount": 0,
        "available": true
    },
    {
        "id": 2,
        "type": "percentual",
        "code": "#30OFF",
        "amount": 30,
        "available": false
    },
    {
        "id": 3,
        "type": "fixed",
        "code": "#10REAIS",
        "amount": 10,
        "available": true
    }
]
```

### Obter informações de um único cupom de desconto

**GET /vouchers/{id}**

```json
{
    "id": 1,
    "type": "shipping",
    "code": "#FRETEGRATIS",
    "amount": 0,
    "available": true
}
```

### Registrar cupom de desconto

**POST /vouchers**

## Compra
### Processar compra
**POST /checkout**

## Autenticação

### Criar sessão de login do usuário
**POST /login**