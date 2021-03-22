# Endpoints

## Produtos

### Obter todos os produtos disponíveis

**GET /products**

```json
[
    {
        "name": "Apple",
        "price": 10.3,
        "available": 10
    },
    {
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

```json
[
    {
        "name": "PineApple",
        "price": 4.3,
        "available": 5
    }
]
```
### Obter informações de um único produto

**GET /products/{id}**

```json
{
    "name": "Apple",
    "price": 10.3,
    "available": 10
}
```
### Atualizar informações de um produto

**PUT /products/{id}**

```json
{
    "name": "NewApple",
    "price": 10.3,
    "available": 5
}
```

### Excluir um produto

**DELETE /products/{id}**

Exclui as informações daquele produto, identificado pela sua ID

## Cupons de desconto

### Obter cupons de desconto

**GET /vouchers**

```json
[
    {
        "type": "shipping",
        "code": "#FRETEGRATIS",
        "amount": 0,
        "available": true
    },
    {
        "type": "percentual",
        "code": "#30OFF",
        "amount": 30,
        "available": false
    },
    {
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
    "type": "shipping",
    "code": "#FRETEGRATIS",
    "amount": 0,
    "available": true
}
```

### Registrar cupom de desconto

**POST /vouchers**

```json
{
    "type": "shipping",
    "code": "#FRETESOHOJEGRATIS",
    "amount": 20,
    "available": true
}
```
### Atualizar informações de um cupom de desconto

**PUT /vouchers/{id}**

```json
{
    "type": "shipping",
    "code": "#FRETESOHOJEGRATIS",
    "amount": 20,
    "available": false
}
```

### Excluir informações de um cupom de desconto

**DELETE /vouchers/{id}**

Exclui as informações daquele voucher, identificado pela sua ID

## Compra
### Processar compra
**POST /checkout**

## Autenticação

### Criar sessão de login do usuário

### Registrar um usuário
**POST /users**

```json
  {
      "name": "usuario",
      "email": "usuario@user.com.br",
      "senha": "123456789",
   }
```
### Obter Informações de um usuário
**GET /users/{id}**

```json
{
    "name": "usuario",
    "email": "usuario@user.com.br",
}
```
## Pedido

### Registrar um pedido de um usuário

**POST /users/{id}/orders**
```json
   {
      "products": [{ "product_id": "BzqfFaz12z1o", "amount": 5 }, {"product_id": "pqRaWaS91z1o", "amount": 9 }],
      "voucher_id": "sdSzXaz17z1y",
      "date": "21/03/2021"
   }
```
### Obter Informações de um pedido

**POST /users/{id}/orders**
```json
   {
      "products": [{ "product_id": "sdfaWaz12z1o", "amount": 5 }, {"product_id": "sdfaWaz12z1o", "amount": 9 }],
      "voucher_id": "sdfaSsI85z1o",
      "date": '21/03/2021'
   }
```