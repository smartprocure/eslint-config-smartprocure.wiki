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

When you want a function that always returns the same primitive value, it can be more concise to use _.constant.

#### `'lodash-fp/prefer-get': 'warn'`

When writing an expression like a && a.b && a.b.c just to make sure the path exists, it is more readable to use the functions _.get, _.set and _.has instead.

#### `'lodash/prop-shorthand': ['error', 'always']`

When using certain method in lodash such as map, it's possible to use the _.property callback shorthand. This rule will enforce whether or not to use shorthand when possible to keep consistency in your code.

#### `'lodash/prefer-reject': 'error'`

In some cases, using _.filter with a negative condition could be made shorter or clearer when using _.reject, especially when replacing would allow using a Lodash shorthand. This rule warns in those cases, when negating a property of the first parameter.

#### `'import/no-unresolved': ['error', { commonjs: true }]`

Ensures an imported module can be resolved to a module on the local filesystem, as defined by standard Node require.resolve behavior.

#### `'mocha/no-exclusive-tests': 'error'`

Prevents CI passing when it shouldn't

#### `'mocha/no-pending-tests': 'error'`

We shouldn't write tests unless they have... tests...

#### `'mocha/no-skipped-tests': 'error'`

We shouldn't skip tests.

#### `'mocha/handle-done-callback': 'error'`

If using async tests we should invoke the done callback

#### `'mocha/no-global-tests': 'error'`

We should use the describe block since we can.

#### `'mocha/no-return-and-callback': 'error'`

It can be confusing to have both methods used in a test or hook, and from Mocha v3 on, causes the test to fail in order to force developers to remove this source of confusion.

#### `'mocha/no-sibling-hooks': 'error'`

It is possible to declare a hook multiple times inside the same test suite, but it can be confusing. It is better to have one hook handle the whole of the setup or teardown logic of the test suite.

#### `'mocha/no-identical-title': 'error'`

We shouldn't have multiple tests with the same title.

#### `'jest/no-disabled-tests': 'error'`

We shouldn't disable tests when checking in code.

#### `'jest/no-focused-tests': 'error'`

We shouldn't isolate tests in our code.

#### `'jest/no-identical-title': 'error'`

See above for Mocha.

#### `'jest/valid-expect': 'error'`

We shouldn't use non-standard expect methods in Jest.
