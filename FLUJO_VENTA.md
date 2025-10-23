# Flujo de Venta — POS Botica Nova Salud

1) Acceso POS (rol admin o cajero)
2) Búsqueda rápida: code|name (autocomplete) y selección
3) Carrito en sesión: agrega/edita/elimina ítems, calcula subtotales y total
4) Confirmar: envía checkout
5) Servidor (transacción):
   - lockForUpdate de productos
   - valida stock >= qty
   - decrementa stock
   - crea sale y sale_items
6) Respuesta: éxito → limpia carrito y muestra mensaje. En error → rollback y muestra causa.

Alertas
- Stock bajo: stock <= min_stock
- Vencimiento 30 días: expires_at entre hoy y hoy+30

Seguridad
- Middleware role para restringir rutas
- Validaciones de entrada y límites (qty >= 1, precios >= 0)
