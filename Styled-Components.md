## Set Up

1. Run `npm install babel-plugin-macros --save-dev`

_babel-plugin-macros_ defines a standard interface for libraries that want to use compile-time code transformation without requiring the user to add a babel plugin to their build system (other than babel-plugin-macros, which is ideally already in place).

2. Run `npm install --save styled-components styled-theming`

Use _macros_ to import styled components

```
import styled from 'styled-components/macro'
```

## Theming


## Links 

- [Theming in React with Styled Components](https://medium.com/@rossbulat/creating-themes-in-react-with-styled-components-6fce744b4e54)