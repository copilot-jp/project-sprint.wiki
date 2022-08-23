# 1. はじめに
Project Sprintは、[CC BY-SA 4.0ライセンス](https://github.com/copilot-jp/project-sprint/blob/master/LICENCE.md)で提供されるオープンなメソッドで、コントリビューターと呼ばれる有志のユーザーによって定義 / 改善を繰り返してかたちづくられています。このページでは、Project Sprint プロジェクト ならびにこの [GitHubリポジトリ](https://github.com/copilot-jp/project-sprint/tree/master) の運用ルールについてご案内します。このリポジトリをご覧になるとき、Project Sprintに関する疑問や意見を伝えたいとき、そしてコントリビューターとして参加するときにぜひご参照ください。

Project Sprintには事務局メンバーとして[@motoi](https://github.com/motoi) 、[@Satoshi-Matsumoto](https://github.com/Satoshi-Matsumoto) 、[@KokoroKagawa](https://github.com/KokoroKagawa)がおり、さらに[@yoneyama-tomohiro](https://github.com/yoneyama-tomohiro)や[@nanamikagwa](https://github.com/nanamikagwa)がProject Sprint の思想に共感し、コントリビューターとしてメソッドのアップデートに貢献してくれています。Project Sprintに興味をお持ちの方は、誰もが自由にコントリビューターとして参加することができます。Project Sprintの内容への疑問や課題認識のフィードバックはもちろんのこと、たとえばタイポのご指摘ひとつでもお寄せくださるだけで、あなたはProject Sprintの進化や発展に貢献してくださるコントリビューターの一員として歓迎されます。

◆コントリビューター規範（Code of Conduct）　[日本語版](https://github.com/codeofconduct)[Code of Conduct](https://github.com/copilot-jp/project-sprint/blob/master/codeofconduct_en.md)

# 2. 参加方法 - IssuesとDiscussions
GitHub上で、このリポジトリに関するあらゆることを自由に議論したり相談したりすることができます。

## 2.1 Issues
[Issues](https://github.com/copilot-jp/project-sprint/issues)には、Project Sprintの記述に反映されるべき課題がIssueとして並んでいます。Issueの作成からリリースまでの流れは、この次の項目で御案内します。

Issueとして成立するためには、IssueのAssigneeが当該Issueを読めば自身のアクションを開始できる程度に情報が整理されている必要があります。従って、それぞれのIssueでは、課題認識の経緯や問題意識、Project Sprintの記述に落とし込む際の参考となる調査や議論の結果等の必要情報ができる限り見やすく整理された形で記載されていなくてはなりません。

Issueには、おおむね以下の3種類があります。
- **新規の文面の記述**  
起票者は、Project Sprintに追加すべきだと考えた新たな概念や記述について資料を準備し、Issueを作成します。このIssueにアサインされたコントリビューターは、起票者が提供した資料をもとに実際の記述への落とし込みを行います。この段階では、文面を作成するための材料はある程度揃っているものの、Project Sprintのウェブサイト上での適切な挿入箇所や修正箇所が特定されていないことが多いため、まずは該当箇所を特定します。特定の確度が高い場合にはブランチを切り修正案を作成して起票者に確認を依頼しますが、特定に迷いがある場合にはまず、必要に応じてたたき台を準備し、どの箇所が適切かを起票者と議論します。文面の作成に当たって具体例や追加材料が必要な場合には、起票者にメンションをつけてアサインを譲ります。  
起票者は、コントリビューターからの依頼やアサインに応じて、適切な修正箇所を話し合ったり、文面を作成するために必要な資料や具体例を準備したりします。Issueのアサインを譲られた場合、実際の文面作成作業に入る段階でコントリビューターにアサインを戻します。  
- **既存の文面に対する違和感や修正依頼**  
起票者は、Project Sprintのウェブサイト上の文面やウェブサイトそのもの（デザインやリンク構造など）に違和感を覚えたり修正が必要だと考えた場合、問題となる箇所を特定してIssueを作成し、事務局に対応を依頼します。
事務局は、このIssueのファシリテーションやトリアージを行い、適切なコントリビューターをアサインします。  
アサインを受けたコントリビューターは、必要に応じて起票者と会話しながら修正方針を決定し、修正案を作成します。作成に当たって具体例や追加材料が必要な場合には、起票者にメンションをつけてアサインを譲ります。  
起票者は、コントリビューターからの依頼やアサインに応じて、適切な修正箇所を話し合ったり、文面を作成するために必要な資料や具体例を準備したりします。Issueのアサインを譲られた場合、実作業に入る段階でコントリビューターにアサインを戻します。  
- **意見・感想**  
記述内容やウェブサイトそのものへの追記・修正以外にも、Project Sprintに対して何らかの意見や感想を抱いた場合、自由にIssueを立てることができます。  
漠然とした意見や感想から会話が広がり、議論や課題認識が生まれることがあります。事務局は、必要に応じてこのIssueのファシリテーションやトリアージを行い、上記の「新規の文面の記述」「既存の文面に対する違和感や修正依頼」に該当する場合には、適切なコントリビューターをアサインします。  
この時点では明確な課題認識に至らなかった場合、起票者は会話が終了した段階でIssueをクローズします。  

## 2.2 Discussions
[Discussions](https://github.com/copilot-jp/project-sprint/discussions)は気軽で自由なコミュニケーションの場です。Project Sprintの記述に関することやデザイン・リンク構造等が主なトピックになりますが、こうした内容に限らず、自由にDiscussionを作成することができます。主に次の３つのカテゴリーが活用されています。
- [Development](https://github.com/copilot-jp/project-sprint/discussions/categories/development)：近い将来にIssueとして対応していきたいトピックに関する議論が行われます。
- [Ideas](https://github.com/copilot-jp/project-sprint/discussions/categories/ideas)：Project Sprintをよりよくするための様々なアイデアが投稿されます。
- [Q&A](https://github.com/copilot-jp/project-sprint/discussions/categories/q-a)：Project Sprintに関する素朴な疑問やテンションが投稿されます。  

Project Sprintに関して質問や意見がおありの際には、基本的にDiscussionsに投稿いただくとよいでしょう。投稿後事務局内のコントリビューターがフィードバックをお返しし、必要に応じて投稿者や他のコントリビューターと会話をしながら、Issue化が必要かどうかを検討します。それぞれのDiscussionにおいて十分な議論や情報の整理が行われ、IssueとしてProject Sprintへの記述に取り掛かれる状態になったら、事務局内のコントリビューターが対応するIssueを起票します。その後のIssueのファシリテーション・トリアージとリリース管理も事務局が担います。

タイポの発見等議論の余地のない指摘に関しては、Discussionを経由せずに直接Issueを起票いただいても構いません。また、Project Sprint上の記述に関して具体的な修正内容を提案したい場合は、Pull Requestの利用も可能です。GitHubの画面右上にあるForkボタンをクリックすると、ご利用のGitHubアカウントに紐付いた本リポジトリのコピーが作成されます。このコピーのことをフォークと呼びます。フォークリポジトリの中ではお好きなように変更を加えていただいて構いません。加えた変更をこのリポジトリに追加したい任意のタイミングで、フォークリポジトリからPull Requestを作成してください。なお、既に本リポジトリをフォークされている場合は、修正提案用のブランチを任意の名前で作成した上で、Pull Requestを作成してください。
Pull Requestが作成されると、コントリビューターの中のレビュー担当者が責任を持って明確かつ実用的なフィードバックを返します。 Pull Requestの作成者が、ご自身の役目としてフィードバックに対応してください。 また、状況によっては2人以上のレビュー担当者からフィードバックが返されたり、アサインされていないレビュー担当者からのフィードバックが来ることがある点もご注意ください。

# 3. Issueの作成からリリースまでの流れ
**(1) Issueの作成**  
- Project Sprintに課題や改善点を見つけたり意見を持ったりしたコントリビューターや、Discussionでの議論を取りまとめた事務局内のコントリビューターが、Issueの起票を行います。[Issue一覧](https://github.com/copilot-jp/project-sprint/issues)右上にあるNew Issueボタンから新しいIssueを作成し、タイトルと本文を記載します。Assignees、Labels、Projects、Milestoneといった項目は、事務局やIssueの対応担当者によって設定されるため、記入の必要はありません。 

**(2) Issue確認・課題の明確化**  
Issueが作成された後、事務局は必要に応じてIssueのファシリテーションやトリアージを行った後、進行方法や対応すべき期日を検討した上で適切なコントリビューターをアサインします。 必要であれば、作成者と会話しながらこれらの点を決定していきます。課題や論点が不明確な場合、作成者にIssueをアサインして明確化を依頼したり、別途Discussionを作成して議論をしたりすることもあります。
事務局は、以下ができるようになる程度まで議題を明確化します。必要に応じて、課題を二つ以上のIssueに分割することもあります。    
　a) FeedbackかQuestionかのラベルを付ける。  
　b) メソッド（CODE）の内容に関するものかそれ以外かを判別し、それぞれ対応するProject Boardに振り分ける。  
　c) 何が達成されたらそのIssueがクローズできるかが分かる。  
事務局は、このIssue確認を週次で実施し、週次定例Meet Up時までに、すべてのIssueの議題を明確にしておきます。  

**(3) Issueの優先度付け**  
事務局は、週次定例Meet Upで、その週に上がった新規のIssueをレビューします。その場で、既存のIssueに新規のIssueを加えて優先度付けを行い、決定された優先度をProject Boardに反映させます。  

**(4) 個別のIssueへの対応**  
事務局は、それぞれのIssueを適切なコントリビューターにアサインします。CODEに関するものは基本的に[@KokoroKagawa](https://github.com/KokoroKagawa)がAssigneesとなって対応し、[@motoi](https://github.com/motoi)のレビューを経て対応完了とします。  
コントリビューターは、個々のIssueの対応を基本的に非同期で進めます。各コントリビューターは、自身が作成者となったIssueを中心に、全Issueに関し積極的に議論に参加します。他のコントリビューターに意見やレビューを求める場合は、メンションをつけてアサインを譲ります。一つのIssueにつき、'Assignees'は必ず一人となるようにします。  
事務局は、進行が滞っているIssueのファシリテーションを行ったり、自ら修正案を提案したりします。事務局はこの対応を、Project Boardの"Prioritized"の上位にあるIssueから実施します。  
コントリビューターは全Issueのいずれに関し進行や会話を行っても構いませんが、事務局はあくまで優先順位に従って対応します。  

**(5) Issueのクローズ**  
Issueの対応が完了したら、原則として対応を担当したコントリビューターがIssueをクローズし、Project Boardの"Done"へ移動させます。  
ただし、多くの人が会話に参加したり対応内容が複雑になったりした場合は、クローズの前に事務局がファシリテーションを行うこともあります。

**(6) リリース内容の確認**  
事務局は、メジャーアップデートまたはマイナーアップデートに該当するIssueの対応が完了したタイミングで、関連するIssueや前回のリリース以降にクローズまたは対応完了されたIssueを確認し、リリース内容の範囲を確定します。次回のリリースの日程を決め、当該リリース日に、確認したIssueをすべてリリースします。  
頻回のリリースで混乱を招くのを避けるため、パッチ及びリビジョンにあたるIssueのみでリリースを行うことは基本的に避けます。

**(7) リリース**  
事務局は、前回のリリース時に、今回のリリースの管理用ブランチと、その管理用ブランチをMasterにマージするためのPull Requestを、[予め作成](https://github.com/copilot-jp/project-sprint/wiki/Method-operation-rules#12-%E3%83%AA%E3%83%AA%E3%83%BC%E3%82%B9%E7%AE%A1%E7%90%86%E7%94%A8%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%AE%E4%BD%9C%E6%88%90)しておきます。一度のリリースに際して複数の完了済みIssueがある場合は、それぞれのIssueに対応する複数のブランチを、一つのPull Requestにまとめます。リリース作業時には、Pull Request名の冒頭の[WIP]を消去します。リリース範囲や規模に応じてバージョンを決め、リリースノートを作成して、Pull Requestを実施します。リリースノートの作成のために個別のブランチを作成する必要はなく、今回のリリースで対応されるいずれかのIssueのためのブランチの中で作業をします。  
変更箇所は[リリースノート](https://projectsprint.org/releasenotes.html)及び[Releases](https://github.com/copilot-jp/project-sprint/releases)に記載されます。  

# 4. ブランチルール
## 4.1 ブランチの種類
ブランチには、以下の2種類があります。  
  
- **リリース管理用のブランチ**  
命名ルール：vX.Y.Z  
※X=メジャーアップデート、Y=マイナーアップデート、Z=パッチ及びリビジョン  
  
- **各Issueに紐づいたブランチ**  
命名ルール：issueNo  
　例：#123  
※一つのIssueについて、ブランチは原則一つとします。  
※一つの更新内容について複数のIssueにまたがって会話がされている場合、それらを一つのIssueにマージし、更新内容とブランチが一対一対応になるようにします。  

## 4.2 リリース管理用のブランチの作成
各回のリリース後、次回リリースに向けて、まず以下2点を行います。  
  
- **Master から、次回リリース用の管理ブランチを作成する**  
管理ブランチの命名ルール：vX.Y.Z  
※X=メジャーアップデート、Y=マイナーアップデート、Z=パッチ及びリビジョン  
  
- **管理ブランチをMasterにマージするためのPull Requestを作成する**  
Pull Requestの命名ルール：vX.Y.Z  
※X=メジャーアップデート、Y=マイナーアップデート、Z=パッチ及びリビジョン  
※最終的なリリース作業に入るまでは、冒頭に[WIP]を記載する。  
例：[WIP] v2.1.0  

# 5. バージョン管理ルール
**メジャーアップデート**   
- メソッドに大幅な修正や方向性の変更があった場合

**マイナーアップデート**  
- ディレクトリ構造の変更  
- ディレクトリ名の変更  
- 新規URLの追加  
- 既存URLの削除  
- 各ドキュメント内の第二・第三・第四見出しレベルの見出し名の変更や構成変更を伴うような修正   

**パッチ**  
- マイナーアップデート以下リビジョン以上の修正  

**リビジョン**  
- 誤字脱字の修正。文字校正レベルの修正

# 6. 言語について
このGitHubリポジトリでのディスカッションは日本語で行われます。将来的にリポジトリ内のドキュメント群について英語版が整備された後、英語でのディスカッションが可能な運用体制をつくる予定です。
Project Sprint is the methodology for a diverse and cross-functional teams to drive projects that produce complex outputs in highly uncertain environments and situations. The source code for the Project Sprint is hosted on Github and uses a service called GitBook for publishing its documentation. Discussion in the [GitHub repository](https://github.com/copilot-jp/project-sprint/tree/master) should be done in Japanese until English version of documents are made. However, if you have any questions, opinions or anything else though you cannot use Japanese, please contact @KokoroKagawa in English.

Project Sprintの英語バージョンは、日本語バージョンのリリースがあったタイミングで、修正・更新を開始します。
その際、「英語バージョンの更新」というIssue及びこれに紐づくブランチを立て、その中で作業します。差分は、前回のリリース管理用ブランチがmasterブランチにマージされた際のdiffで把握します。    
英語バージョンは、修正・更新が完了した段階で最も近い日本語版のリリースのタイミングに併せてリリースされます。  


