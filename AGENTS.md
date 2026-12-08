> 共通の規約は /Users/naoya-nakamoriq/Documents/Github/harness-pluginsv2/AGENTS.md にある。ここには、この repository だけの規則を置く。

# domain-modeling

この repository は、業務知識の資料（business-knowledge）から実装前の責務と境界を議論するドメインモデルの叩き台を作る skill `model-domain` を配布する。インストール対象は package `domain-modeling` 一つで、公開入口は `plugins/domain-modeling/skills/model-domain/` だけである。内部 skill は持たない。

- ドメインモデルは議論に使うので、図が主役である。資料の形は `model-domain` の `assets/templates/domain-model.md` が持ち、判断の違いは `assets/examples/domain-model.example.md` が見せる。検査が読む目印も、この template が持つ。文章の書き方は write-doc の書くときの規範に、図の描き方は write-doc の図解ガイドに従い、写しを持たない。
- 業務知識の資料は、bdd-discovery-and-formulation が作ったものを入力として受け取るだけで、書き換えない。業務知識に無い業務の語や決まりを確定させない。設計上の仮名は、候補と分かるようにして議論に使える。
- 利用者に問うときは `grill` を、資料を保存するときは `write-doc` を呼び、どちらも同梱しない。`write-doc` には文書型を指定せず、template を追加で従う資料として渡す。設定ファイルは置かず、保存先は依頼で受け取る。
