It is an example of __*setting up env*__ and __*first component dev*__ :

## Install

```
$ npm i -g @storybook/cli
$ cd my-react-app
$ getstorybook
```

## Run
```
$ npm i --save-dev @storybook/react
$ npm run storybook
```

### open browser localhost:6006
![storybook_example](https://user-images.githubusercontent.com/5538753/27967267-f915095e-6374-11e7-9b72-63e5995d2e24.jpg)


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

#### Git commit
[https://github.com/wahengchang/react-redux-boilerplate/commit/aa2f4d6fd0ce55525bf471904eb82683a3d5d9a6](https://github.com/wahengchang/react-redux-boilerplate/commit/aa2f4d6fd0ce55525bf471904eb82683a3d5d9a6)

## Reference
 - [https://storybook.js.org/basics/quick-start-guide/
](https://storybook.js.org/basics/quick-start-guide/)
 - [https://storybook.js.org/basics/slow-start-guide/
](https://storybook.js.org/basics/slow-start-guide/)
