# css 設計の考え方

## atomic design
- [atomic design](http://bradfrost.com/blog/post/atomic-web-design/) をベースとする
  - atoms : 最小要素のオブジェクト。 _atoms.scss ファイルに記入する。 css クラスの命名規則は `.a__*`
  - molecules : 複数の atom オブジェクトからなるモジュールのようなもの。 _molecules.scss ファイルに記入する。 css クラスの命名規則は`.mol__*`　
  - organisms : ページの大まかなレイアウトに関連する css を書く。 _organisms.scss ファイルに記入する。 css クラスの命名規則は `.org__*`

## その他注意点
- 原則、いずれの場合もレイアウトが崩れないように整理して書くことを心がける。 css が崩れる可能性があると予期できる場合はコメントを書く。
- クラス名を付ける際に、複数単語をつなげて記入したい場合は `-` でつなげる。 `e.g. .mol__qa-pannel`
- 構造的には atoms, molecules, organism と分解できるが、明らかにひとまとめに書いた方がわかりやすいものは、一つに書いてよいがコメントは書いておく。
- pc, smp で css を分けるが、共通で使用できるもの ( `colors.scss` など ) は共通で利用する
- form 関連の css は量が多くなり可読性が低くなることが想定されるため、forms ディレクトリを設けて、その配下に `_atoms.scss, _molecules.scss, _organisms.scss` ファイルを配置する

# css ファイル構成
- styleshhets
 - application.css.scss
 - common
   - 共通のスタイル
 - pc
   - _atoms.scss
    - _molecules.scss
    - _organisms.scss
    - fomrs
      - _atoms.scss
      - _molecules.scss
      - _organisms.scss
 - smp
   - _atoms.scss
    - _molecules.scss
    - _organisms.scss
    - fomrs
      - _atoms.scss
      - _molecules.scss
      - _organisms.scss