# Next.js Core Concepts Part 2

This project demonstrates key Next.js features, including data fetching, loading UI with skeletons, and client-side state management. The data is sourced from the [Taxi Kitchen API](https://taxi-kitchen-api.vercel.app/#api-routes).

## Data Fetching

Data fetching in this project is primarily done using server components with `async/await`. This approach allows for fetching data on the server side before the page is rendered and sent to the client.

### API Endpoints

The following API endpoints from the [Taxi Kitchen API](https://taxi-kitchen-api.vercel.app/#api-routes) are used:

- **Get random foods:** `https://taxi-kitchen-api.vercel.app/api/v1/foods/random?search={query}`
- **Get single food details:** `https://taxi-kitchen-api.vercel.app/api/v1/foods/{id}`
- **Get all reviews:** `https://taxi-kitchen-api.vercel.app/api/v1/reviews`

### Fetching in Server Components

In `src/app/foods/page.jsx`, a list of foods is fetched based on a search query. The `getFoods` function is an `async` function that uses `fetch` to get the data. The `{ next: { revalidate: 10 } }` option is used for incremental static regeneration, which means the data will be re-fetched at most once every 10 seconds.

```javascript
const getFoods = async (search) => {
  const res = await fetch(
    `https://taxi-kitchen-api.vercel.app/api/v1/foods/random?search=${search}`,
    { next: { revalidate: 10 } }
  );
  const data = await res.json();
  await new Promise((resolve) => setTimeout(resolve, 1000));
  return data.foods || [];
};
```

### Dynamic Routes and Static Generation

In `src/app/foods/[id]/page.jsx`, we fetch details for a single food item. `generateStaticParams` is used to pre-render the pages for the specified food IDs at build time, improving performance.

```javascript
export function generateStaticParams() {
  return [{ id: "52898" }, { id: "52955" }, { id: "52926" }];
}
```

### Client-Side Data Fetching

In `src/app/reviews/page.jsx`, reviews are fetched on the client side using `useEffect` and `useState`. This is useful for data that is not critical for the initial page load or that changes frequently.

```javascript
"use client";
import React, { useEffect, useState } from "react";

// ...

useEffect(() => {
    fetch("https://taxi-kitchen-api.vercel.app/api/v1/reviews")
        .then((res) => res.json())
        .then((data) => {
        setReviews(data.reviews || []);
        setLoading(false);
        });
}, []);
```

## Loading UI and Skeletons

To improve user experience during data fetching, this project uses loading skeletons. Next.js automatically shows `loading.jsx` from the same directory when data fetching is in progress in a server component.

-   `src/app/foods/loading.jsx`: This component is shown while the list of foods is being fetched.
-   `src/app/foods/[id]/loading.jsx`: This component is shown while the details of a single food are being fetched.
-   `src/app/reviews/ReviewLoading.jsx`: This is a custom loading component used for the client-side fetched reviews.

## State Management

Client-side state management is handled using React's Context API.

### Cart Management

`src/context/CartProvider.jsx` creates a `CartContext` to manage the shopping cart. The `CartProvider` component wraps the application and provides the cart state and an `addToCart` function to all components that need it.

```javascript
"use client";
import React, { createContext, useState } from "react";

export const CartContext = createContext();
const CartProvider = ({ children }) => {
  const [cart, setCart] = useState([]);

  const addToCart = (item) => {
    setCart([item, ...cart]);
  };
  
  const cartInfo = {
    addToCart,
    cart,
  };
  return <CartContext.Provider value={cartInfo}>{children}</CartContext.Provider>;
};

export default CartProvider;
```

This allows components like `CartItems.jsx` to access and display the items in the cart without prop drilling.
