====== ex4: MA plot ======

MA plot は2グループの遺伝子発現を視覚化する便利な散布図である。マイクロアレイ解析でもRNAseq解析でも頻用される。

<code>
M = log(intensityB / intensityA)       # log of the ratio = 発現量の比
A = log(sqrt(intensityA * intensityB)) # intensity average of log intensity = 発現量の相乗平均
</code>


''arab2.txt'' のデータでMA plotを書いてみよう。(ex3の手続きによってデータを変数datに読み込み済とする)

Q1) m1 vs m2 のMA-plot を書きなさい。

基本形
<code>
M <- log2(dat$m2 / dat$m1)
A <- log2(sqrt(dat$m1 * dat$m2))
plot(A, M)
</code>

ただしこのままではエラーが発生する。

エラー対応と少し見栄えを良くするために、スクリプトを修正。

<code>
M <- log2(dat$m2 + 1) - log2(dat$m1 + 1)
A <- 1/2 * (log2(dat$m2 + 1) + log2(dat$m1 + 1))
plot(A, M, col="gray", pch=16, cex=0.4, ylim=c(-8,8))
</code>

コメント：edgeRにはより気の利いたMAplotを描画するコマンドが定義されている。ほかのRNAseq解析用パッケージやマイクロアレイ解析用パッケージにも同様のコマンドが用意されている場合が多い。ただ、MAプロットくらいは自力で作製できるようにしておきたい。

