## Real-life example: Imagine a user placing an order. If the user clicks "Place Order" three times, I don't want the browser to send three requests.

> Here is a simple React example:

```Typescript
import { useRef, useState } from "react";

function OrderForm() {
  const [isSubmitting, setIsSubmitting] = useState(false);
  const submittingRef = useRef(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();

    // Stop another submission immediately
    if (submittingRef.current) return;

    submittingRef.current = true;
    setIsSubmitting(true);

    try {
      const response = await fetch("/api/orders", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ productId: 101 })
      });

      if (!response.ok) {
        throw new Error("Order submission failed");
      }

      alert("Order placed successfully!");
    } catch (error) {
      alert("Something went wrong. Please try again.");
    } finally {
      submittingRef.current = false;
      setIsSubmitting(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Submitting..." : "Place Order"}
      </button>
    </form>
  );
}

```

## Idempotency key

> frontend

```js
const key = crypto.randomUUID();

await fetch("/api/payments", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Idempotency-Key": key,
  },
  body: JSON.stringify({ amount: 500 }),
});
```

> backend

```js
const processedPayments = new Map();

app.post("/api/payments", async (req, res) => {
  const key = req.headers["idempotency-key"];

  // Check whether this request was already processed
  if (processedPayments.has(key)) {
    return res.json(processedPayments.get(key));
  }

  // Process the payment only once
  const payment = {
    paymentId: 101,
    status: "SUCCESS",
  };

  processedPayments.set(key, payment);

  return res.json(payment);
});
```

## Use Database Constraints as a Final Safety Layer
```prisma
model User {
  id    Int    @id @default(autoincrement())
  email String @unique
}
```
