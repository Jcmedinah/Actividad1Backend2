# API de Producto – MockAPI
**Estudiante:** Jean Medina - Carlos Perez

---

## 📌 Descripción del Proyecto

Esta API permite gestionar un recurso llamado **producto**, representando dulces dentro de un catálogo.
La API fue creada usando **MockAPI** y probada mediante **Postman**.

---

## 🌐 URL Base de la API

```
https://698778478bacd1d773ed76ec.mockapi.io
```

### Endpoint principal
```
/producto
```

Ejemplo completo:
```
https://698778478bacd1d773ed76ec.mockapi.io/producto
```

---

## 🧱 Modelo de Datos (Schema)

```json
{
  "id": "string",
  "name": "string",
  "calories": "string",
  "tags": ["string"],
  "mainIngredient": {
    "name": "string",
    "type": "string"
  },
  "requiresRefrigeration": false
}
```

---

## 🧪 Bitácora de Operaciones CRUD (Postman)

### 🔍 GET – Obtener todos los productos

- **Endpoint:** `/producto`
- **Método:** GET
- **Status Code:** `200 OK`

**Respuesta JSON:**
```json
[
  {
    "id": "1",
    "name": "Gomitas de frutas",
    "calories": "140 kcal",
    "tags": ["gomita", "frutal"],
    "mainIngredient": {
      "name": "Gelatina",
      "type": "gelificante"
    },
    "requiresRefrigeration": false
  },
  {
    "id": "2",
    "name": "Chocolate con leche",
    "calories": "210 kcal",
    "tags": ["chocolate", "lácteo"],
    "mainIngredient": {
      "name": "Cacao",
      "type": "cocoa"
    },
    "requiresRefrigeration": false
  }
]
```

---

### 🔍 GET – Obtener producto por ID

- **Endpoint:** `/producto/1`
- **Método:** GET
- **Status Code:** `200 OK`

**Respuesta JSON:**
```json
{
  "id": "1",
  "name": "Gomitas de frutas",
  "calories": "140 kcal",
  "tags": ["gomita", "frutal"],
  "mainIngredient": {
    "name": "Gelatina",
    "type": "gelificante"
  },
  "requiresRefrigeration": false
}
```

---

### ➕ POST – Crear un producto

- **Endpoint:** `/producto`
- **Método:** POST
- **Status Code:** `201 Created`

**Cuerpo enviado:**
```json
{
  "name": "Dulce de leche en barra",
  "calories": "250 kcal",
  "tags": ["lácteo", "barra"],
  "mainIngredient": {
    "name": "Leche",
    "type": "lácteo"
  },
  "requiresRefrigeration": true
}
```

**Respuesta JSON:**
```json
{
  "id": "3",
  "name": "Dulce de leche en barra",
  "calories": "250 kcal",
  "tags": ["lácteo", "barra"],
  "mainIngredient": {
    "name": "Leche",
    "type": "lácteo"
  },
  "requiresRefrigeration": true
}
```

---

### ✏️ PUT – Actualizar un producto

- **Endpoint:** `/producto/3`
- **Método:** PUT
- **Status Code:** `200 OK`

**Cuerpo enviado:**
```json
{
  "name": "Dulce de leche artesanal",
  "calories": "260 kcal",
  "tags": ["lácteo", "artesanal"],
  "mainIngredient": {
    "name": "Leche",
    "type": "lácteo"
  },
  "requiresRefrigeration": true
}
```

**Respuesta JSON:**
```json
{
  "id": "3",
  "name": "Dulce de leche artesanal",
  "calories": "260 kcal",
  "tags": ["lácteo", "artesanal"],
  "mainIngredient": {
    "name": "Leche",
    "type": "lácteo"
  },
  "requiresRefrigeration": true
}
```

---

### 🗑️ DELETE – Eliminar un producto

- **Endpoint:** `/producto/3`
- **Método:** DELETE
- **Status Code:** `200 OK`

**Respuesta JSON:**
```json
{}
```

---

## 📊 Resumen Final de Endpoints

| Endpoint        | Método HTTP | Descripción                   | Status Code |
|-----------------|------------|-------------------------------|-------------|
| /producto       | GET        | Obtener todos los productos   | 200 OK      |
| /producto/{id}  | GET        | Obtener producto por ID       | 200 OK      |
| /producto       | POST       | Crear un producto             | 201 Created |
| /producto/{id}  | PUT        | Actualizar un producto        | 200 OK      |
| /producto/{id}  | DELETE     | Eliminar un producto          | 200 OK      |

---

## ✅ Conclusión

La API cumple con todas las operaciones CRUD requeridas.
Las respuestas JSON documentadas corresponden al modelo de datos definido inicialmente y simulan fielmente el comportamiento de MockAPI al ser consumida desde Postman.

---
