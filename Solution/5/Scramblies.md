Complete the function `scramble(str1, str2)` that returns `true` if a portion of `str1` characters can be rearranged to match `str2`, otherwise returns `false`.

**Notes:**

- Only lower case letters will be used (a-z). No punctuation or digits will be included.
- Performance needs to be considered.

## Examples

```python
scramble('rkqodlw', 'world') ==> True
scramble('cedewaraaossoqqyt', 'codewars') ==> True
scramble('katas', 'steak') ==> False
```
### Solution

```
export function scramble(str1: string, str2: string): boolean {
  let s2 = str2.split('')
  let i =0
  while(s2.length>0){
    let s2l = str2.split(s2[i]).length
    let s1l = str1.split(s2[i]).length
    if(s2l>s1l) return false
    s2 = s2.join('').replaceAll(s2[i], '').split('')
  }
  return true
}
```
