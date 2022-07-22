```json
{
  "settings": {

    /* Use global phpcs for all the things. */
    "SublimeLinter.linters.phpcs.working_dir": "/Users/aubreypwd/Sites/project",
    "SublimeLinter.linters.phpcs.executable": "/Users/aubreypwd/Sites/project/vendor/bin/phpcs",

    /* Use global eslint for all the things. */
    "SublimeLinter.linters.eslint.working_dir": "/Users/aubreypwd/Sites/project",
    "SublimeLinter.linters.eslint.executable": "/Users/aubreypwd/Sites/project/node_modules/.bin/eslint",
    "SublimeLinter.linters.eslint.args": "--config /Users/aubreypwd/Sites/project/.eslintrc",
  },
  "folders":
  [
    ...
  ]
}
```

When you install `@aubreypwd/wpcs` you will need to tell your Sublime Linter to use the root's setup for PHPCS and eslint. For now, there isn't any CSS, SASS, etc support.