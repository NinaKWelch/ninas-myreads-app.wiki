## Set Up

1. Run `npm install babel-plugin-macros --save-dev`

_babel-plugin-macros_ defines a standard interface for libraries that want to use compile-time code transformation without requiring the user to add a babel plugin to their build system (other than babel-plugin-macros, which is ideally already in place).

2. Run `npm install --save styled-components`

Use _macros_ to import styled components

```
import styled from 'styled-components/macro'
```

## Theming

1. Crete _src/theme.js_ file

```

```

2. Import _theme_ to _index.js

```
...
import { ThemeProvider } from 'styled-components/macro'
import theme from './theme'

ReactDOM.render(
  <ThemeProvider theme={theme}>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </ThemeProvider>,
  document.getElementById('root')
)
```


## Links 

- [Theming in React with Styled Components](https://medium.com/@rossbulat/creating-themes-in-react-with-styled-components-6fce744b4e54)
- [Styled Components Theming](https://www.styled-components.com/docs/advanced#theming)
- [styled-theming](https://www.npmjs.com/package/styled-theming)
- [babel-plugin-macros](https://github.com/kentcdodds/babel-plugin-macros)
- [How to use Themes in styled-components](https://dev.to/aromanarguello/how-to-use-themes-in-styled-components-49h)
- [How to Redesign Unsplash Using Styled Components](https://www.sitepoint.com/using-styled-components/)