### AppConst
* 概要
<br>定数を管理するクラス
* 参照方法
	* App.Const
* returns
	* TILES(Array)
	* getTileInfo(function)
* TILES
	* 概要
<br>Tileオブジェクトを予め複数持つ配列。
<br>萬子・筒子・索子・字牌の全種類を１つずつ持つ。
	* Tileオブジェクト
		* 変数
			* id(String)
			<br>group+numの値、Tileを一意に特定可能。
			* name(String)
			<br>Tileの名前。一萬など。
			* group(String)
			<br>Tileのグループ識別子。萬子(m)、筒子(p)、索子(s)、字牌(j)
			* num(Number)
			<br>Tileの数値。一萬なら１。東西南北白發中は１～７を割り当て。
			* sort(Number)
			<br>萬子１～９、筒子１～９、索子１～９、東西南北白發中の順に１～３１を割り当て。
https://github.com/clubFriday-takep/Mahjongg/projects/1#column-3668752