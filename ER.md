# Diagrama ER — Botica Nova Salud

Entidades
- users (id, name, email, password, role enum[admin,cashier], timestamps)
- products (id, code unique, name, lab, price, stock, min_stock, expires_at, timestamps)
- sales (id, user_id FK users.id, total, timestamps)
- sale_items (id, sale_id FK sales.id, product_id FK products.id, qty, price, subtotal, timestamps)

Relaciones
- users 1—N sales
- sales 1—N sale_items
- products 1—N sale_items

Notas
- Índices: products.code unique; FKs con restricciones; transacciones en ventas.
