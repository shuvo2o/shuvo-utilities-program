# shuvo-utilities-program

Small utility package with three simple functions:
- sum: sums numbers
- multiply: multiplies numbers
- capitalize: capitalizes the first character of a string

## Install
```bash
npm install shuvo-utilities-program
# or
yarn add shuvo-utilities-program
```

## Usage

ESM
```js
import { sum, multiply, capitalize } from 'shuvo-utilities-program';

sum(1, 2, 3);             // 6
multiply(2, 3, 4);       // 24
capitalize('hello');     // 'Hello'
```

CommonJS
```js
const { sum, multiply, capitalize } = require('shuvo-utilities-program');

sum(4, 5);               // 9
multiply(3, 5);          // 15
capitalize('world');     // 'World'
```

## API

- sum(...numbers)
    - Params: number...
    - Returns: number — the sum of all arguments.
    - Notes: Non-number values are ignored (or coerce with Number()) — avoid passing NaN.

- multiply(...numbers)
    - Params: number...
    - Returns: number — the product of all arguments.
    - Notes: If no arguments provided, returns 1.

- capitalize(str)
    - Params: string
    - Returns: string — input with the first character converted to uppercase (other characters unchanged).
    - Examples:
        - capitalize('foo') -> 'Foo'
        - capitalize('') -> ''

## Examples

Sum an array
```js
import { sum } from 'shuvo-utilities-program';
const values = [1, 2, 3];
sum(...values); // 6
```

Chain operations
```js
import { sum, multiply } from 'shuvo-utilities-program';
const total = multiply(sum(1, 2), 3); // 9
```

## Tests
Add simple unit tests using your preferred test runner (Jest, Mocha, etc.). Example (Jest):
```js
test('sum works', () => expect(sum(1,2,3)).toBe(6));
test('capitalize works', () => expect(capitalize('a')).toBe('A'));
```

## Contributing
- Fork the repo, create a feature branch, open a PR.
- Keep changes small and include tests.

## License
MIT

-----Thank You!!--------