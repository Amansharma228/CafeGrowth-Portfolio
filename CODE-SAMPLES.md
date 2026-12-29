# Selected source excerpts

These excerpts come from the customer-facing DigitalMenu.jsx component of CafeGrowth. They demonstrate frontend engineering patterns without publishing the full commercial source code, private backend logic, configuration, or customer data. The examples are excerpts, not a standalone application.

## 1. Abortable data fetching with retry state

React's effect lifecycle starts an API request, validates the response, records the current retry state, and cancels the request when the component unmounts or retries. The endpoint shown is the public fictional café menu.

```jsx
useEffect(() => {
  const controller = new AbortController()
  async function loadMenu() {
    try {
      const response = await fetch('/api/businesses/urban-brew/menu', { signal: controller.signal })
      const data = await response.json()
      if (!response.ok || !Array.isArray(data.items)) throw new Error(data.message || 'The menu could not be loaded')
      if (!controller.signal.aborted) setResult({ retry, items: data.items })
    } catch (error) {
      if (!controller.signal.aborted) setResult({ retry, error: error.message })
    }
  }
  loadMenu()
  return () => controller.abort()
}, [retry])
```

This prevents a completed but obsolete request from updating the current menu state.

## 2. Derived menu data and category filters

The component derives the categories and display items from the loaded data rather than duplicating this information in separate state variables.

```jsx
const current = result?.retry === retry ? result : null
const items = current?.items ?? []
const categories = [null, ...new Set(items.map((item) => item.category))]
const filtered = category === null ? items : items.filter((item) => item.category === category)
```

## 3. AI workflow example (synthetic input)

The custom marketing skill was tested using 150 coupon claims, 45 redeemed, 75 active and 30 expired. These reconcile to 30% redeemed, 50% active and 20% expired. The skill then recommends a draft campaign and an evaluation plan; it does not send messages or modify the database.

The figures are illustrative test data, not recorded customer or revenue results.
