---
# Carrito
### Objeto `shoppingCart`

```javascript
const shoppingCart = {
  items: [],
  total: 0,
};
```

---

### Función `addToCart`

```javascript
function addToCart(productName, productPrice) {
  // Agregar el producto al carrito
  shoppingCart.items.push({
    name: productName,
    price: productPrice,
  });

  // Actualizar el contenido del carrito en el modal
  updateCartModal();

  // Mostrar una alerta indicando que el producto se agregó correctamente
  alert('Producto agregado al carrito');
}
```

---

### Función `updateCartModal`

```javascript
function updateCartModal() {
  // Obtener el cuerpo de la tabla y el total en el modal
  const cartTableBody = document.getElementById('cartTableBody');
  const totalPrice = document.getElementById('totalPrice');

  // Borrar el contenido actual de la tabla
  cartTableBody.innerHTML = '';

  // Recorrer los productos en el carrito y agregar filas a la tabla
  shoppingCart.items.forEach(product => {
    const row = document.createElement('tr');
    row.innerHTML = `
      <td></td>
      <td>${product.name}</td>
      <td>${product.price}$</td>
      <td class="qty"><input type="text" class="form-control" id="input1" value="1"></td>
      <td>${product.price}$</td>
      <td>
        <a href="#" class="btn btn-danger btn-sm">
          <i class="fa fa-times"></i>
        </a>
      </td>
    `;
    cartTableBody.appendChild(row);
  });

  // Calcula y actualiza el total
  shoppingCart.total = shoppingCart.items.reduce((total, product) => total + product.price, 0);
  totalPrice.textContent = shoppingCart.total + '$';
}
```

---

### Función `removeFromCart`

```javascript
function removeFromCart(productName, price) {
  // Obtén el carrito actual almacenado en localStorage
  const cart = JSON.parse(localStorage.getItem('cart')) || [];

  // Encuentra el índice del producto en el carrito
  let productIndex = -1;
  for (let i = 0; i < cart.length; i++) {
    if (cart[i].name === productName) {
      productIndex = i;
      break;
    }
  }

  if (productIndex !== -1) {
    // Elimina el producto del carrito
    cart.splice(productIndex, 1);

    // Actualiza el carrito en localStorage
    localStorage.setItem('cart', JSON.stringify(cart));

    // Actualiza la tabla del carrito en el modal
    updateCartTable();

    // Calcula el nuevo total y actualiza el precio total
    calculateTotal();
  }
}
```

---