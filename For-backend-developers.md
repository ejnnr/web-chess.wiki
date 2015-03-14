# PHP Coding Guidelines
## Indentation
Please use tabs for indenting and spaces for aligning correctly. So if you wanted to indent the code inside a function, you would use tabs, but if you wanted to align something inside a comment block, you would use spaces to do so.

## Curly Braces
For defintitions like functions and classes, curly braces go into an extra line, but for if or switch statements or loops they don't.

## Naming conventions
Class names start with a capital letter always, functions and variables never do so.
If a name is composed of several words, camelCase is used.
Constants are completely in capitals and use underscores for seperation of different words.

# Composer
This project uses composer. If you haven't installed it yet, you can get it from http://getcomposer.org

# Unit Testing
We use PHPUnit. You don't have to install it manually since it is installed by composer.

All Tests should go into tests/