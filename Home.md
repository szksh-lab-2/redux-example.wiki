公式のCounterサンプルがとてもシンプルで分かりやすい

https://github.com/reactjs/redux/tree/master/examples/counter

```
$ git clone reactjs/redux
$ cd redux/examples/counter/src
```

view(component)でイベントが起きたら storeのdispatchメソッドにActionを渡して呼び出す。
ActionはActionCreatorで生成する。
viewのrootコンポーネントでstoreを受け取りstore.getState()でデータを取得する。
storeはcreateStore関数にreducerを渡すことで生成される。
reducerは現在のstateとactionを受け取って新しいstateを返す純粋な関数。

ActionCreatorは上記のサンプルにはないが、todosサンプルにはある。
パラメータを受け取ってActionを返す関数。

