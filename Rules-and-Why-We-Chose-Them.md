#### `'eqeqeq': ['warn', 'always']`

There should be very few and deliberate times we use `==` over `===`.

#### `'arrow-body-style': ['error', 'as-needed']`

We should always use arrow function shorthand for return unless we can't.

#### `'prefer-spread': 'error'`

We should grab and pass arrays of function arguments with the spread operator.

#### `'prefer-rest-params': 'warn'`

We should use the rest operator instead of the `arguments` variable.

#### `'prefer-template': 'error'`

We should make use of template strings instead of manual concatenation.

#### `'no-duplicate-imports': 'error'`

Don't duplicate your imports.

#### `'wrap-iife': 'error'`

We should wrap immediately-invoked function expressions to visually show our intention.

#### `'no-console': ['warn', { allow: ['warn', 'error', 'info'] }]`

We shouldn't abuse console.log and only use the deliberate methods to show intention.

#### `'no-unneeded-ternary': 'error'`

If you can use `||` instead of a ternary, the `||` should be used.

#### `'one-var': ['error', 'never']`

Assigning multiple variables at once can get visually confusing.

#### `'no-empty': 'off'`

We shouldn't have empty functions.

#### `'no-implicit-coercion': ['error', { allow: ['!!', '~'] }]`

Coercing types should be done explicitly.

#### `'no-return-assign': 'error'`

The return of a function should not be used to assign variables to new values.

#### `'no-return-await': 'error'`

It's unnecessary to do `return await` on an async function, so we shouldn't do it.

#### `'object-shorthand': ['error', 'always', { avoidExplicitReturnArrows: true }]`

We should use object shorthand since it's cleaner (unless using immediately returning arrow functions).

#### `'react/prefer-stateless-function': 'error'`

No react components that use `class` unless absolutely necessary.

#### `'react/jsx-uses-vars': 'error'`

This is to prevent unused variables in JSX.

#### `'react/jsx-uses-react': 'error'`

We need to make sure we actually use React when using JSX.

#### `'react/react-in-jsx-scope': 'error'`

We need to make sure we have React available before using JSX.

#### `'react/self-closing-comp': 'error'`

It doesn't make sense to have `<span></span>` when you can do `<span />`.

#### `'react/void-dom-elements-no-children': 'error'`

Prevents abusing dom elements by adding children to dom elements that don't support children.

#### `'lodash-fp/use-fp': 'error'`

Always use `lodash/fp` over just `lodash`

#### `'lodash-fp/no-for-each': 'error'`

There shouldn't be any reason to use a `forEach` in a functional manner.

#### `'lodash-fp/no-argumentless-calls': 'error'`

When using something like `_.flow`, we shouldn't manually invoke functions in it since it's passed and then invoked.

#### `'lodash-fp/no-unused-result': 'error'`

Since we use FP, we create new values--they should be used.

#### `'lodash-fp/prefer-flat-map': 'error'`

It's pointless to do `_.flatten(_.map())` when we can just do `_.flatMap()`

#### `'lodash-fp/no-extraneous-iteratee-args': 'error'`

Lodash FP has iteratee arguments capped, so we shouldn't attempt to accept them.

#### `'lodash-fp/no-single-composition': 'error'`

Don't use something like `_.flow(_.head)` when you can just do `_.head`.

#### `'lodash-fp/no-chain': 'warn'`

Use `_.flow` instead of `_.chain`.

#### `'lodash-fp/no-extraneous-args': 'error'`

Lodash FP has arguments capped on methods, so we shouldn't attempt to pass them.

#### `'lodash-fp/no-extraneous-function-wrapping': 'warn'`

If possible, don't wrap function invocations with other functions when composing functions.

#### `'lodash-fp/no-submodule-destructuring': 'error'`

This prevents unexpected behavior when importing Lodash.

#### `'lodash-fp/prefer-composition-grouping': 'error'`

When using `_.filter` and `_.reject` and shorthands, you might want to use `_.overEvery` and `_.overSome`. When using the `_.map` shorthand, you might want to use `_.get`.

#### `'lodash-fp/prefer-constant': ['warn', { arrowFunctions: false }]`



#### `'lodash-fp/prefer-get': 'warn'`

#### `'lodash/prop-shorthand': ['error', 'always']`

#### `'lodash/prefer-reject': 'error'`

#### `'lodash/prefer-lodash-method': 1`

#### `'import/no-unresolved': ['error', { commonjs: true }]`

#### `'mocha/no-exclusive-tests': 'error'`

#### `'mocha/no-pending-tests': 'error'`

#### `'mocha/no-skipped-tests': 'error'`

#### `'mocha/handle-done-callback': 'error'`

#### `'mocha/no-global-tests': 'error'`

#### `'mocha/no-return-and-callback': 'error'`

#### `'mocha/valid-suite-description': 'error'`

#### `'mocha/no-sibling-hooks': 'error'`

#### `'mocha/no-identical-title': 'error'`

#### `'jest/no-disabled-tests': 'error'`

#### `'jest/no-focused-tests': 'error'`

#### `'jest/no-identical-title': 'error'`

#### `'jest/valid-expect': 'error'`
