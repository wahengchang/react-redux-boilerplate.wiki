 - Jest is use as test runner


# Action Creator

Thunk middleware, which is tested
```js
  helloWorld : () => {
    return (dispatch, getState) => {
      return dispatch({
        type: HELLO_WORLD,
      })
    }
  }
```

as 
```js
import helloActionCreator from '../../src/actions/index.js'

describe('helloActionCreator', () => {
  it('should create an action for HelloWorld', () => {
      const dispatch = jest.fn();
      helloActionCreator.helloWorld()(dispatch, {});
      expect(dispatch).toBeCalledWith({ type: 'HELLO_WORLD' });
  })
})

```



## Reference
[https://gist.github.com/kolodny/50e7384188bb5dc41ebb](https://gist.github.com/kolodny/50e7384188bb5dc41ebb)

