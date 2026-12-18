<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Suisan-dev — プロダクトはdomaid。ガイドラインと実測で検証する。最初の分野は医療情報。" src="assets/header-light.svg" width="100%">
</picture>

<br>

医療、金融、行政のように決まりの多い分野では、守るべきガイドラインや規制が何重にもあります。大手は過去の導入の知見を使えますが、新しく参入する開発者は、どの要件が自分のシステムに当てはまり、それをどう確かめればよいかを手探りで探すことになります。

Suisan-devは、その足りない知見をAIと実測で補う検証基盤 **domaid** を開発しています。開発者は [Suisan-neki](https://github.com/Suisan-neki) です。

<br>

### How it works

<table>
<tr>
<td width="140" valign="top"><sub>01 &nbsp;PROPOSE</sub></td>
<td valign="top">AIエージェントが、コードと分野のガイドラインを照らし合わせ、不足しそうな点と、そこを突く試験を検証案にまとめる。</td>
</tr>
<tr>
<td width="140" valign="top"><sub>02 &nbsp;RUN</sub></td>
<td valign="top">検証基盤が、対象のアプリを試験環境で実際に動かし、応答・ログ・保存データを記録する。</td>
</tr>
<tr>
<td width="140" valign="top"><sub>03 &nbsp;JUDGE</sub></td>
<td valign="top">記録した事実だけで「満たす」「満たさない」「未確認」を判定し、根拠と修正用のプロンプトを返す。AIは判定しない。</td>
</tr>
</table>

### Repositories

<table>
<tr>
<td width="140" valign="top"><sub>CORE</sub></td>
<td valign="top"><b>domaid</b> &nbsp;<sub>Rust · TypeScript · 非公開で開発中</sub><br>検証基盤の本体。試験環境の構築、実行、記録、判定を担う。</td>
</tr>
<tr>
<td width="140" valign="top"><sub>AGENT</sub></td>
<td valign="top"><a href="https://github.com/Suisan-dev/domaid-ai"><b>domaid-ai</b></a> &nbsp;<sub>Python · 公開</sub><br>domaidに組み込むAIエージェント。ガイドラインとの照合、検証案の下書き、結果の説明を担う。</td>
</tr>
</table>

<br>

<sub>domaid = domain（専門分野）+ aid（支援）。基盤の本体は分野に依存させず、分野ごとの文書と見本を差し替えて使う。最初の分野は医療。</sub>
