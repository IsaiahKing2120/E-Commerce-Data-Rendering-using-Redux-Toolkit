React + Redux Cart
Small e-commerce demo I built to practice wiring React to Redux for shared cart state.

What this is
Global cart state using Redux Toolkit (createSlice)

Components share the same store (<Provider>): ProductList, Cart, CartItem, Header

Actions: addItem, removeItem, clearCart

Derived values: item count and cart total recalc on every update
