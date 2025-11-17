https://www.codewars.com/kata/58daa7617332e59593000006/train/typescript
Find the number with the most digits.

If two numbers in the argument array have the same number of digits, return the first one in the array.

**Solution**
```
export class Kata {
  static findLongest(array:number[]):number {
    let result = array[0]
    array.forEach(i => result = `${i}`.length>`${result}`.length?i:result)
    return result
  }
}
```

