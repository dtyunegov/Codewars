You've been provided with an array of itinerary `routes`, decipher the **precise destinations** he will visit in the correct sequence according to his meticulously planned itineraries.

## Example

Based on the provided routes:

```
[ [USA, BRA], [JPN, PHL], [BRA, UAE], [UAE, JPN] ]
```

The correct sequence of destinations is:

```
"USA, BRA, UAE, JPN, PHL"
```

**Note:**

- You can safely assume that there will be _no duplicate locations_ with distinct `routes`.
- All `routes` provided will have _non-empty itineraries_.
- There will always be _at least one (1)_ route connecting one waypoint to another.

### Solution
```
export function findRoutes(routes: string[][]): string {
  let m = new Set()
  routes.flat().forEach(i => {
    m.add(i)
  })
  return m.values().reduce((a,c)=> a+', '+c, '')
}
```