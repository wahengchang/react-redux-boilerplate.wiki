It is an example of __*setting up env*__ and __*first component dev*__ :

## Install

```
$ npm i -g @storybook/cli
$ cd my-react-app
$ getstorybook
```



## Troubleshooting

#### sh: start-storybook: command not found

[Issue on git/storybook](https://github.com/storybooks/storybook/issues/1426#issuecomment-313639873)

```
sh: start-storybook: command not found
npm ERR! file sh
```

solution

```
$ npm i --save-dev @storybook/react
$ npm run storybook
```

## Reference
 - [https://storybook.js.org/basics/quick-start-guide/
](https://storybook.js.org/basics/quick-start-guide/)
 - [https://storybook.js.org/basics/slow-start-guide/
](https://storybook.js.org/basics/slow-start-guide/)
