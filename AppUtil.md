### AppUtil
* 概要
<br>アプリ内で利用するユーティリティ関数群を管理するクラス。
* 参照方法
<br>App.Util
* returns
	* getRandom(function)
	* objectSort(function)
	* scaling(function)
	* colorAddToCd(function)
	* colorCdToAdd(function)
* getRandom(function)
	* 概要
	　<br>最小値と最大値の間のランダムな値を返却するメソッド。
	* 引数
		* min(integer)
		* max(integer)
	* returns
		* random(integer)
* objectSort(function)
	* 概要
	　<br>任意のオブジェクト配列を指定のキーでソートするメソッド。
	* 引数
		* data(Array<object>)
		* key(string)
		* order(string)：'asc'(昇順)のみ指定可能、なにも指定しない・そのほかの場合は降順
	* returns
		* data(Array<object>)：ソート後のオブジェクト
