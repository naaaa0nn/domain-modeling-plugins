> 共通の規約は /Users/naoya-nakamoriq/Documents/Github/harness-pluginsv2/AGENTS.md にある。ここには、この repository だけの規則を置く。

# domain-modeling

この repository は、業務知識の資料（business-knowledge）から実装前の責務と境界を議論するドメインモデルの叩き台を作る skill `model-domain` を配布する。インストール対象は package `domain-modeling` 一つで、公開入口は `plugins/domain-modeling/skills/model-domain/` だけである。内部 skill は持たない。

- ドメインモデルは議論に使うので、図が主役である。資料の形、書き方の要点、検査が読む目印は `model-domain` の `assets/templates/domain-model.md` が持ち、判断の違いは `assets/examples/domain-model.example.md` が見せる。
- 集約の境界は、業務知識の守る結果から導く。どの時点でも成り立つ結果は一つの集約で、後で揃えばよい結果は別の集約と ID の参照で守る。境界が業務領域の区切りとずれたら、決めずに未決として返す。
- 入力は業務知識の資料で、受け取るだけで書き換えない。誰が作ったかには頼らない。業務知識に無い業務の語や決まりを確定させない。設計上の仮名は、候補と分かるようにして議論に使える。
- ほかの plugin を呼ばず、名前も書かない。作業の途中で利用者に問わず、結果を変える分からないことは未決として返して止まる。設定ファイルは置かず、保存先は依頼で受け取る。
