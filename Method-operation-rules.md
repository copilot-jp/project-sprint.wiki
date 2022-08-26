# 1. はじめに
このページでは、Project Sprint プロジェクト ならびにこの [GitHubリポジトリ](https://github.com/copilot-jp/project-sprint/tree/master) の運用ルールについてご案内します。このリポジトリをご覧になるとき、Project Sprintに関する疑問や意見を伝えたいとき、そしてコントリビューターとして参加するときにぜひご参照ください。

Project Sprintには、プロジェクトの方向性やProject Sprintの構築に責任を持つメンテナーとして[@motoi](https://github.com/motoi) と[@KokoroKagawa](https://github.com/KokoroKagawa)がいます。さらに、[@Satoshi-Matsumoto](https://github.com/Satoshi-Matsumoto) 、[@yoneyama-tomohiro](https://github.com/yoneyama-tomohiro)、[@nanamikagwa](https://github.com/nanamikagwa)がProject Sprint の思想に共感し、コントリビューターとしてメソッドのアップデートに貢献してくれています。Project Sprintに興味をお持ちの方は、誰もが自由にコントリビューターとして参加することができます。Project Sprintの内容への疑問や課題認識のフィードバックはもちろんのこと、たとえばタイポのご指摘ひとつでもお寄せくださるだけで、あなたはProject Sprintの進化や発展に貢献してくださるコントリビューターの一員として歓迎されます。

◆[コントリビューターとしての参加の方法](https://github.com/copilot-jp/project-sprint/wiki/%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%BF%E3%83%BC%E3%81%A8%E3%81%97%E3%81%A6%E3%81%AE%E5%8F%82%E5%8A%A0%E3%81%AE%E6%96%B9%E6%B3%95)

◆コントリビューター規範（Code of Conduct）　[Japanese](https://github.com/copilot-jp/project-sprint/blob/master/CODE_OF_CONDUCT.md) / [English](https://github.com/copilot-jp/project-sprint/blob/master/CODE_OF_CONDUCT_en.md)

# 2. 参加方法
GitHub上で、このリポジトリに関するあらゆることを自由に議論したり相談したりすることができます。

## 2.1 Discussions
[Discussions](https://github.com/copilot-jp/project-sprint/discussions)は気軽で自由なコミュニケーションの場です。Project Sprintに関して質問や意見がおありの際には、基本的にDiscussionsに投稿いただくとよいでしょう。Project Sprintの記述に関することやデザイン・リンク構造等が主なトピックになりますが、こうした内容に限らず自由にDiscussionを作成することができます。漠然とした意見や感想から会話が広がり、議論や課題認識が生まれることも多くありますので、些細なことでもぜひ投稿してみてください。

主に次の３つのカテゴリーが活用されています。
- [Development](https://github.com/copilot-jp/project-sprint/discussions/categories/development)：近い将来にIssueとして対応していきたいトピックに関する議論が行われます。
- [Ideas](https://github.com/copilot-jp/project-sprint/discussions/categories/ideas)：Project Sprintをよりよくするための様々なアイデアが投稿されます。
- [Q&A](https://github.com/copilot-jp/project-sprint/discussions/categories/q-a)：Project Sprintに関する素朴な疑問やテンションが投稿されます。  

それぞれのDiscussionにおいて十分な議論や情報の整理が行われ、IssueとしてProject Sprintへの記述に取り掛かれる状態になったら、対応するIssueが起票されます。Issueの起票は誰が行っても構いませんが、不明点や不安がある場合にはメンテナーがサポートします。その後のIssueのファシリテーション・トリアージとリリース管理もメンテナーが担います。なお、タイポの発見等議論の余地のない指摘に関しては、Discussionを経由せずに直接Issueを起票いただいても構いません。

## 2.2 Issues
[Issues](https://github.com/copilot-jp/project-sprint/issues)には、Project Sprintの記述に反映されるべき課題がIssueとして並んでいます。Issueの作成からリリースまでの流れは、[次の項目](https://github.com/copilot-jp/project-sprint/wiki/Method-operation-rules#3-issue%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%8B%E3%82%89%E3%83%AA%E3%83%AA%E3%83%BC%E3%82%B9%E3%81%BE%E3%81%A7%E3%81%AE%E6%B5%81%E3%82%8C)でご案内します。

Issueとして成立するためには、IssueのAssigneeが当該Issueを読めば自身のアクションを開始できる程度に情報が整理されている必要があります。従って、それぞれのIssueでは、課題認識の経緯や問題意識、Project Sprintの記述に落とし込む際の参考となる資料や議論の結果等の必要情報ができる限り見やすく整理された形で記載されていなくてはなりません。

## 2.3 Pull Request 
Project Sprint上の記述に関して具体的な修正内容を提案したい場合は、Pull Requestの利用も可能です。GitHubの画面右上にあるForkボタンをクリックすると、ご利用のGitHubアカウントに紐付いた本リポジトリのコピーが作成されます。このコピーのことをフォークと呼びます。フォークリポジトリの中ではお好きなように変更を加えていただいて構いません。加えた変更をこのリポジトリに追加したい任意のタイミングで、フォークリポジトリからPull Requestを作成してください。なお、既に本リポジトリをフォークされている場合は、修正提案用のブランチを任意の名前で作成した上で、Pull Requestを作成してください。

Pull Requestが作成されると、コントリビューターの中のレビュー担当者が責任を持って明確かつ実用的なフィードバックを返します。 Pull Requestの作成者が、ご自身の役目としてフィードバックに対応してください。 また、状況によっては2人以上のレビュー担当者からフィードバックが返されたり、アサインされていないレビュー担当者からのフィードバックが来ることがある点もご注意ください。

# 3. Issueの作成からリリースまでの流れ
**(1) Issueの作成**  
- Project Sprintに課題や改善点を見つけたり意見を持ったりしたメンテナーやコントリビューターがIssueの起票を行います。[Issue一覧](https://github.com/copilot-jp/project-sprint/issues)右上にあるNew Issueボタンから新しいIssueを作成し、タイトルと本文を記載します。Assignees、Labels、Projects、Milestoneといった項目は、メンテナーやIssueの対応担当者によって設定されるため、記入の必要はありません。 

**(2) Issue確認・課題の明確化**  
Issueが作成された後、メンテナーは必要に応じてIssueのファシリテーションやトリアージを行い、以下ができるようになる程度まで議題を明確化します。必要に応じて、課題を二つ以上のIssueに分割することもあります。    
　a) FeedbackかQuestionかのラベルを付ける。  
　b) メソッド（CODE）の内容に関するものかそれ以外かを判別し、それぞれ対応するProject Boardに振り分ける。  
　c) 何が達成されたらそのIssueがクローズできるかが分かる。  
メンテナーは、このIssue確認を週次で実施し、週次定例Meet Up時までに、すべてのIssueの議題を明確にしておきます。課題や論点が不明確な場合、作成者にIssueをアサインして明確化を依頼したり、別途Discussionを作成して議論をしたりすることもあります。

**(3) Issueの優先度付け**  
メンテナーは、週次定例Meet Upで、その週に上がった新規のIssueをレビューします。その場で、既存のIssueに新規のIssueを加えて優先度付けを行い、決定された優先度をProject Boardに反映させます。  

**(4) 個別のIssueへの対応**  
メンテナーは、それぞれのIssueについて進行方法や対応すべき期日を検討した上で適切なコントリビューターにアサインします。基本的に[@KokoroKagawa](https://github.com/KokoroKagawa)がAssigneesとして必要に応じて起票者と会話しながら対応し、[@motoi](https://github.com/motoi)のレビューを経て対応完了とします。

Issueには、おおむね次の2パターンがあります。

- **新規記述**  
Project Sprintに追加すべき新たな概念や記述について、資料を準備した上で作成されるIssueです。このIssueにアサインされたコントリビューターは、起票者が提供した資料をもとに実際の記述への落とし込みを行います。この段階では、文面を作成するための材料はある程度揃っているものの、Project Sprintのウェブサイト上での適切な挿入箇所や修正箇所が特定されていないことが多いため、まずは該当箇所を特定します。特定の確度が高い場合にはブランチを切り修正案を作成して起票者に確認を依頼しますが、特定に迷いがある場合にはまず、必要に応じてたたき台を準備し、どの箇所が適切かを起票者と議論します。文面の作成に当たって具体例や追加材料が必要な場合には、起票者にメンションをつけてアサインを譲ります。  
起票者は、コントリビューターからの依頼やアサインに応じて、適切な修正箇所を話し合ったり、文面を作成するために必要な資料や具体例を準備したりします。Issueのアサインを譲られた場合、実際の文面作成作業に入る段階でコントリビューターにアサインを戻します。  

- **既存の内容に対する違和感・修正**  
Project Sprintの文面やウェブサイトそのもの（デザインやリンク構造など）に違和感を覚えたり修正が必要だと考えた場合に、問題となる箇所を特定して作成されるIssueです。このIssueにアサインされたコントリビューターは、必要に応じて起票者と会話しながら修正方針を決定し、修正案を作成します。作成に当たって具体例や追加材料が必要な場合には、起票者にメンションをつけてアサインを譲ります。  
起票者は、コントリビューターからの依頼やアサインに応じて、適切な修正箇所を話し合ったり、文面を作成するために必要な資料や具体例を準備したりします。Issueのアサインを譲られた場合、実作業に入る段階でコントリビューターにアサインを戻します。  

コントリビューターは、個々のIssueの対応を基本的に非同期で進めます。各コントリビューターは、自身が作成者となったIssueを中心に、全Issueに関し積極的に議論に参加します。他のコントリビューターに意見やレビューを求める場合は、メンションをつけてアサインを譲ります。一つのIssueにつき、'Assignees'は必ず一人となるようにします。  
メンテナーは、進行が滞っているIssueのファシリテーションを行ったり、自ら修正案を提案したりします。メンテナーはこの対応を、Project Boardの"Prioritized"の上位にあるIssueから実施します。  
コントリビューターは全Issueのいずれに関し進行や会話を行っても構いませんが、メンテナーはあくまで優先順位に従って対応します。  

**(5) Issueのクローズ**  
Issueの対応が完了したら、原則として対応を担当したコントリビューターがIssueをクローズし、Project Boardの"Done"へ移動させます。  
ただし、多くの人が会話に参加したり対応内容が複雑になったりした場合は、クローズの前にメンテナーがファシリテーションを行うこともあります。

**(6) リリース内容の確認**  
メンテナーは、メジャーアップデートまたはマイナーアップデートに該当するIssueの対応が完了したタイミングで、関連するIssueや前回のリリース以降にクローズまたは対応完了されたIssueを確認し、リリース内容の範囲を確定します。次回のリリースの日程を決め、当該リリース日に、確認したIssueをすべてリリースします。  
頻回のリリースで混乱を招くのを避けるため、パッチ及びリビジョンにあたるIssueのみでリリースを行うことは基本的に避けます。

**(7) リリース**  
メンテナーは、前回のリリース時に、今回のリリースの管理用ブランチと、その管理用ブランチをMasterにマージするためのPull Requestを、[予め作成](https://github.com/copilot-jp/project-sprint/wiki/Method-operation-rules#12-%E3%83%AA%E3%83%AA%E3%83%BC%E3%82%B9%E7%AE%A1%E7%90%86%E7%94%A8%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%AE%E4%BD%9C%E6%88%90)しておきます。一度のリリースに際して複数の完了済みIssueがある場合は、それぞれのIssueに対応する複数のブランチを、一つのPull Requestにまとめます。リリース作業時には、Pull Request名の冒頭の[WIP]を消去します。リリース範囲や規模に応じてバージョンを決め、リリースノートを作成して、Pull Requestを実施します。リリースノートの作成のために個別のブランチを作成する必要はなく、今回のリリースで対応されるいずれかのIssueのためのブランチの中で作業をします。  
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


