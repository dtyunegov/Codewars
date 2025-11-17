You will have a list of rationals in the form

```
lst = [ [numer_1, denom_1] , ... , [numer_n, denom_n] ]
```

or

```
lst = [ (numer_1, denom_1) , ... , (numer_n, denom_n) ]
```

where all numbers are positive integers. You have to produce their sum `N / D` in an irreducible form: this means that `N` and `D` have only `1` as a common divisor.
#### Example:

```
[ [1, 2], [1, 3], [1, 4] ]  -->  [13, 12]
1/2  +  1/3  +  1/4     =      13/12
```

#### Note

- See sample tests for more examples and form of results.

#### Solution
```
export function sumFracts(l: number[][]): string|null {
  if(l.length<=1) return null
  
  let a =l[0][0]
  let b =l[0][1]
  
  for(let i =1; i< l.length; i++){
    let aa = l[i][0]
    let bb = l[i][1]
    a = a*bb+aa*b
    b = b*bb
  }
  if(a%b==0) return `${a/b}`
  return delay(a,b)
}

function delay(a:number,b:number): string{
  for(let i =2; i<b;i++){
    if(a%i==0 && b%i==0){
      return delay(a/i,b/i)
    }
  }
  return `[${a}, ${b}]`
}
```