Return the number (count) of vowels in the given string.

We will consider `a`, `e`, `i`, `o`, `u` as vowels for this Kata (but not `y`).

The input string will only consist of lower case letters and/or spaces.

**Solution**
```
export class Kata {
  static getCount(str: string): number {
    return str.split('').reduce((a,c) => ['a', 'e', 'i', 'o', 'u'].includes(c)?a+1:a,0)
  }
}
```