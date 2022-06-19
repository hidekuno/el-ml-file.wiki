https://osdn.net/projects/gauche/lists/archive/devel-jp/
より提供されるアーカイブファイルから記事単位でファイル分割
をする手順を示す。
```
mkdir ${WHERE}
cd ${WHERE}
curl -s -o index.html -L 'https://osdn.net/projects/gauche/lists/archive/devel-jp/'

for F in `grep Gzip index.html | sed -e 's/^.*href..//' -e 's/".*$//'`
do
  curl -s -O -L 'https://osdn.net/projects/gauche/lists/archive/devel-jp/'${F}
done

for F in `ls *gz`
do
  gzip -d $F
  TXT=`echo $F|sed 's/.gz$//'`
  nkf $TXT > foo.tmp
  mv foo.tmp $TXT
done

count=0
for F in `grep Gzip index.html | sed -e 's/^.*href..//' -e 's/".*$//' -e 's/.gz//' |awk '{buf[NR] = $0}END{for(i=NR;0<i;i--){print buf[i]}}'`
do
  cat $F | awk -v cnt=$count '(/^From /){cnt++;filename=sprintf("%05d",cnt)}(!/^From /){print $0 >filename}'
  sepcnt=`grep -a -e '^From ' $F |wc -l`
  count=`expr $count + $sepcnt`
done
rm *.txt *.html
```