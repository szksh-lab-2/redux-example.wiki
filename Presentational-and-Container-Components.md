https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0#.9yi4pbhkz

reactのコンポーネントを以下の2種類に分けて管理する(ディレクトリを分ける)。

* Presential Component
* Container Component

reduxのサンプルでは components ディレクトリと containersディレクトリに分けている

https://github.com/reactjs/redux/tree/master/examples/real-world/src

## Presential Component

* 見た目
* DOMとスタイルを持つ
* **actionやstoreに依存しない**
* props経由でデータやコールバック関数を取得する
* 基本的に自身の状態を持たない(持つとしても、それはデータというよりUIの状態)

## Container Component

* 機能
* DOMとスタイルを持たない(要素をラップするdivくらいは持っても良い)
* 他のコンポーネントにデータやコールバック関数を渡す
* actionに依存する
* 状態を持つ

## 区別するメリット

状態を持たず、actionやstoreに依存しないコンポーネントを、それ以外から分離することで再利用性が高まる。

## Container Component の実装

react-redux の connectメソッドを使う。

* mapStateToProps(state, ownProps): store state を props に変換する関数
* 

