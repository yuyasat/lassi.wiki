# 考え方
- [atomic design](http://bradfrost.com/blog/post/atomic-web-design/) をベースとする
  - atoms : 最小要素のオブジェクト。 _atoms.scss ファイルに記入する。 css クラスの命名規則は `.a__*`
  - molecules : 複数の atom オブジェクトからなるモジュールのようなもの。 _molecules.scss ファイルに記入する。 css クラスの命名規則は `.mol__*`
　- organisms : ページの大まかなレイアウトに関連する css を書く。 _organisms.scss ファイルに記入する。 css クラスの命名規則は `.org__*`


# css ファイル構成
- styleshhets
 - application.css.scss
 - common
   - 共通のスタイル
 - pc
   - _atoms.scss
    - _molecules.scss
    - _organisms.scss
 - smp
   - _atoms.scss
    - _molecules.scss
    - _organisms.scss