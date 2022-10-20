## Parse the contents of the thread using the R language "part 1"
For page creation, there are times when you want to quickly and exhaustively refer to past Oninninkyo thread locally.
For that, we need to create a formatted thread of data.

The R language code below parses the content of a thread and outputs it as a CSV file.

```
rm(list = ls())
gc()
gc()

library(pacman)
pacman::p_load("tidyverse",
               "stringi", 
               "rvest"
               )

# example URL of the "【おにんにん総帥】（　＾ω＾）おにんにん教総合".
url <- "https://uni.5ch.net/test/read.cgi/psy/1325761010/"

page <- read_html(url)
Sys.sleep(1) # wait

page %>%
  html_nodes("h1") %>%
  html_text() %>%
  str_replace_all("\n| ", "") -> title

page %>%
  html_nodes("dt") %>%
  html_text() %>%
  str_replace_all("\n| ", "") -> meta

page %>%
  html_nodes("dd") %>%
  html_text() %>%
  str_replace_all("\n| ", "") -> res

tibble(title = title,
      url = url,
      meta = meta,
      res = res,
) -> dat

write.csv(dat,
          "./Desktop/test.csv",
          fileEncoding = "utf-8"
)
```

The resulting CSV looks like this:

```
"","title","url","meta","res"
"1","【おにんにん総帥】（　＾ω＾）おにんにん教総合","https://uni.5ch.net/test/read.cgi/psy/1325761010/","1：神も仏も名無しさん：2012/01/05(木)19:56:50.86ID:4EuSco/K","（　＾ω＾）おにんにん教徒の憩いの場だお禁欲と節制の神こと事象の予見者・偉大なるおにんにん総帥を崇めましょう！※ルール（　＾ω＾）反おにんにん派の書き込みは禁止だお（　＾ω＾）信者でなくてもおにんにん教に興味を持ってる人の書き込みは歓迎だお（　＾ω＾）おにんにん総帥をおちんちん呼ばわりする低俗なレスは絶対許さないお"
"2","【おにんにん総帥】（　＾ω＾）おにんにん教総合","https://uni.5ch.net/test/read.cgi/psy/1325761010/","2：神も仏も名無しさん：2012/01/05(木)23:34:07.68ID:ROBrUFiX","阿含宗桐山教祖の逮捕歴昭和二十七年八月十六日詐欺容疑、契約違反の容疑で逮捕警視庁西新井署十二月手形詐欺容疑で逮捕千葉県松戸署二十八年八月酒税法違反私文書偽造容疑逮捕警視庁防犯課二十九年三月酒税法違反私文書偽造に対する第一審判決五月入所十月東京高裁酒税法と私文書偽造により有罪"
"3","【おにんにん総帥】（　＾ω＾）おにんにん教総合","https://uni.5ch.net/test/read.cgi/psy/1325761010/","3：神も仏も名無しさん：2012/01/06(金)18:59:43.55ID:kWrcUJFR","　　　　　／　　　　　　　　　　　　　　　　　　　　　＼　　　　/　　,r'""j　　　　　　　　　　　　　　　i^'!、　　ヽ　　　　/　　</´　　　　　　　　　　　　　　　　｀ヾ>　　.:;i,　　　　,l　　　　　　　　_,._,.　　　　　　　_,._,.　　　　　　.:.:l,　　　　|　　　　　　　<(ヅ,>　　　　　<(ヅ,>　　　　　...:.::|　　　　!　　　　　　　｀￣´　　　.　｀￣´　　　..::::::!　　　　｜　　　　　　　　　　ﾉ.:.:;i,　　　　　　...::::::.:::|　　　　!　　　　　　　　　　（.::.;人..;:::）　　　　　...:.:::::.:::::::::!　　　　ヽ、　　　　　　　　　｀´　｀´　　　........::..::..::.::::::::/　　　　　＼......,,,,,,,_　　　　　　　　　.....:::::::::::::::::::::::::／　※おにんにん総帥とは　おにんにん教の総帥であり、禁欲と節制の神である。　以前は天使のヒエラルキーの上級天使・熾天使だったが、ゼウスに迎えられ神となった。　現在はエリュシオンで暮らしつつも、内藤スレをそっと見守り影で支えている偉大な存在である。　淫乱で自慰行為ばかりする愚かな饅頭に対しても慈悲深く、圧倒的なカリスマ性を持つ。　しかしながら残念な事に、偉大なるおにんにん総帥をヘラ呼ばわりする内藤も少数派だが存在する。　早朝に内藤スレに現れて「起きて社会活動を始めなさい！」と一喝する光景を良く見かけていたが、最近は現れていない。　それは、おにんにん総帥が各自の自律性を重んじた一種の愛情の形であるが、　多くの淫乱で怠け者な饅頭はそれを知らない。"

...

"998","【おにんにん総帥】（　＾ω＾）おにんにん教総合","https://uni.5ch.net/test/read.cgi/psy/1325761010/","998：神も仏も名無しさん：2012/01/28(土)20:13:16.82ID:IAuw1raO","（　＾＾ω）ホマとイグニスが昔どうちらの総帥様の似顔絵が上手かで喧嘩したことがあったホマね（　＾＾ω）総帥様はどちらも同じくらい上手だと褒めてくれたけど僕たちはどちらも自分の方がj上手だと引かなかったホマ（　＾＾ω）大人になった今あの他愛もない、でも譲れなかったあの想いがきっとゴミカスハートフルなんだホマ"
"999","【おにんにん総帥】（　＾ω＾）おにんにん教総合","https://uni.5ch.net/test/read.cgi/psy/1325761010/","999：神も仏も名無しさん：2012/01/28(土)20:13:44.18ID:al60hhmu","（　＾ω＾）ゴミカスハートフル"
"1000","【おにんにん総帥】（　＾ω＾）おにんにん教総合","https://uni.5ch.net/test/read.cgi/psy/1325761010/","1000：神も仏も名無しさん：2012/01/28(土)20:14:24.35ID:al60hhmu","（　＾ω＾）・・・また会う日まで・・・"
"1001","【おにんにん総帥】（　＾ω＾）おにんにん教総合","https://uni.5ch.net/test/read.cgi/psy/1325761010/","1001：１００１：Over1000Thread","このスレッドは１０００を超えました。もう書けないので、新しいスレッドを立ててくださいです。。。"
```

Execute the following command to convert to JSON.

```
$ npx csvtojson ./Desktop/test.csv | jq  
```

It's a little easier to see, like this:

```
[
  {
    "field1": "1",
    "title": "【おにんにん総帥】（　＾ω＾）おにんにん教総合",
    "url": "https://uni.5ch.net/test/read.cgi/psy/1325761010/",
    "meta": "1：神も仏も名無しさん：2012/01/05(木)19:56:50.86ID:4EuSco/K",
    "res": "（　＾ω＾）おにんにん教徒の憩いの場だお禁欲と節制の神こと事象の予見者・偉大なるおにんにん総帥を崇めましょう！※ルール（　＾ω＾）反おにんにん派の書き込みは禁止だお（　＾ω＾）信者でなくてもおにんにん教に興味を持ってる人の書き込みは歓迎だお（　＾ω＾）おにんにん総帥をおちんちん呼ばわりする低俗なレスは絶対許さないお"
  },
  {
    "field1": "2",
    "title": "【おにんにん総帥】（　＾ω＾）おにんにん教総合",
    "url": "https://uni.5ch.net/test/read.cgi/psy/1325761010/",
    "meta": "2：神も仏も名無しさん：2012/01/05(木)23:34:07.68ID:ROBrUFiX",
    "res": "阿含宗桐山教祖の逮捕歴昭和二十七年八月十六日詐欺容疑、契約違反の容疑で逮捕警視庁西新井署十二月手形詐欺容疑で逮捕千葉県松戸署二十八年八月酒税法違反私文書偽造容疑逮捕警視庁防犯課二十九年三月酒税法違反私文書偽造に対する第一審判決五月入所十月東京高裁酒税法と私文書偽造により有罪"
  },
  {
    "field1": "3",
    "title": "【おにんにん総帥】（　＾ω＾）おにんにん教総合",
    "url": "https://uni.5ch.net/test/read.cgi/psy/1325761010/",
    "meta": "3：神も仏も名無しさん：2012/01/06(金)18:59:43.55ID:kWrcUJFR",
    "res": "　　　　　／　　　　　　　　　　　　　　　　　　　　　＼　　　　/　　,r'\"j　　　　　　　　　　　　　　　i^'!、　　ヽ　　　　/　　</´　　　　　　　　　　　　　　　　｀ヾ>　　.:;i,　　　　,l　　　　　　　　_,._,.　　　　　　　_,._,.　　　　　　.:.:l,　　　　|　　　　　　　<(ヅ,>　　　　　<(ヅ,>　　　　　...:.::|　　　　!　　　　　　　｀￣´　　　.　｀￣´　　　..::::::!　　　　｜　　　　　　　　　　ﾉ.:.:;i,　　　　　　...::::::.:::|　　　　!　　　　　　　　　　（.::.;人..;:::）　　　　　...:.:::::.:::::::::!　　　　ヽ、　　　　　　　　　｀´　｀´　　　........::..::..::.::::::::/　　　　　＼......,,,,,,,_　　　　　　　　　.....:::::::::::::::::::::::::／　※おにんにん総帥とは　おにんにん教の総帥であり、禁欲と節制の神である。　以前は天使のヒエラルキーの上級天使・熾天使だったが、ゼウスに迎えられ神となった。　現在はエリュシオンで暮らしつつも、内藤スレをそっと見守り影で支えている偉大な存在である。　淫乱で自慰行為ばかりする愚かな饅頭に対しても慈悲深く、圧倒的なカリスマ性を持つ。　しかしながら残念な事に、偉大なるおにんにん総帥をヘラ呼ばわりする内藤も少数派だが存在する。　早朝に内藤スレに現れて「起きて社会活動を始めなさい！」と一喝する光景を良く見かけていたが、最近は現れていない。　それは、おにんにん総帥が各自の自律性を重んじた一種の愛情の形であるが、　多くの淫乱で怠け者な饅頭はそれを知らない。"
  },

...

  {
    "field1": "1001",
    "title": "【おにんにん総帥】（　＾ω＾）おにんにん教総合",
    "url": "https://uni.5ch.net/test/read.cgi/psy/1325761010/",
    "meta": "1001：１００１：Over1000Thread",
    "res": "このスレッドは１０００を超えました。もう書けないので、新しいスレッドを立ててくださいです。。。"
  }
]
```

## Parse the contents of the thread using the R language "part 2"
Now try to get multiple Oninninkyo threads. The code is below.

```
rm(list = ls())
gc()
gc()

library(pacman)
pacman::p_load(
  "tidyverse",
  "stringi",
  "rvest"
)

urls <- list(
  # Oninninkyo threads 1 ~ 27
  "https://uni.5ch.net/test/read.cgi/psy/1325761010/",
  "https://uni.5ch.net/test/read.cgi/psy/1327750781/",
  "https://uni.5ch.net/test/read.cgi/psy/1328889186/",
  "https://uni.5ch.net/test/read.cgi/psy/1330833067/",
  "https://anago.5ch.net/test/read.cgi/neet4vip/1340527680/",
  "https://toro.5ch.net/test/read.cgi/siberia/1333020386/",
  "https://toro.5ch.net/test/read.cgi/siberia/1336240072/",
  "https://toro.5ch.net/test/read.cgi/siberia/1341038938/",
  "https://toro.5ch.net/test/read.cgi/siberia/1341138609/",
  "https://toro.5ch.net/test/read.cgi/siberia/1343089717/",
  "https://toro.5ch.net/test/read.cgi/siberia/1343208178/",
  "https://toro.5ch.net/test/read.cgi/siberia/1344859490/",
  "https://toro.5ch.net/test/read.cgi/siberia/1346503392/",
  "https://toro.5ch.net/test/read.cgi/siberia/1346823121/",
  "https://toro.5ch.net/test/read.cgi/siberia/1348986282/",
  "https://toro.5ch.net/test/read.cgi/siberia/1349027051/",
  "https://toro.5ch.net/test/read.cgi/siberia/1351403560/",
  "https://toro.5ch.net/test/read.cgi/siberia/1352723287/",
  "https://toro.5ch.net/test/read.cgi/siberia/1354343934/",
  "https://toro.5ch.net/test/read.cgi/siberia/1356692122",
  "https://toro.5ch.net/test/read.cgi/siberia/1359776314/",
  "https://toro.5ch.net/test/read.cgi/siberia/1362959934/",
  "https://toro.5ch.net/test/read.cgi/siberia/1367344186/",
  "https://toro.5ch.net/test/read.cgi/siberia/1373900023/",
  "https://toro.5ch.net/test/read.cgi/siberia/1387686882/",
  "https://mastiff.5ch.net/test/read.cgi/siberia/1395630708/",
  "https://mastiff.5ch.net/test/read.cgi/siberia/1411492634/",
  "https://mastiff.5ch.net/test/read.cgi/siberia/1442207814/"
)

get_thread <- function(url) {
  filename <- paste(
    "./Desktop/results/",
    str_extract(url, "[0-9]{10}"), ".csv",
    sep = ""
  )

  # Fails if "1333020386" thread etc is utf-8. latin1 works fine.
  page <- read_html(url, encoding = "latin1")
  Sys.sleep(1) # wait

  page %>%
    html_nodes("h1") %>%
    html_text() -> title

  page %>%
    html_nodes("dt") %>%
    html_text() -> meta

  page %>%
    html_nodes("dd") %>%
    html_text() -> res

  tibble(
    title = title,
    url = url,
    meta = meta,
    res = res,
  ) -> dat

  write.csv(dat,
    filename,
    fileEncoding = "latin1"
  )
}

lapply(urls, get_thread)
```

Convert from latin1 to utf-8 and merge all threads into one.

```
$ cd ./Desktop/results
$ cat ./* | nkf -w > all_thread.csv
```

Then, convert from CSV to JSON. Formatted with jq.

```
$ npx csvtojson all_thread.csv | jq > all_thread.json       
```

All threads are ready for parsing! 🎉 

## Example of parsing using jq.

1. Extract Schnabel's post. Show title and post.

```
$ jq '.[] | select(.meta | contains("シュナーベル")) | { title: .title, res: .res}' all_thread.json
{
  "title": "【おにんにん総帥】（　＾ω＾）おにんにん教★２",
  "res": " （；＾ω＾）人  （；＾ω＾）感激に身体が震えておりますお…！  （　＾ω＾）いただいた名前に恥じぬよう、精進してまいりますお。 "
}
{
  "title": "【おにんにん総帥】（　＾ω＾）おにんにん教★２",
  "res": " （　＾ω＾）人  （　＾ω＾）それではおにんにん総帥様、イグニス様、皆様、おやすみなさいませですお "
}
{
  "title": "【おにんにん総帥】（　＾ω＾）おにんにん教★２",
  "res": " （　＾ω＾）人 "
}

...
```

2. Shows what Eos posted for the first time.

```
$ jq '[.[] | select(.meta | contains("エオス"))][0]' all_thread.json
{
  "field1": "373",
  "title": "【おにんにん総帥】（　＾ω＾）おにんにん教★20",
  "url": "https://toro.5ch.net/test/read.cgi/siberia/1359776314/",
  "meta": "373 ：エオス：2013/02/20(水) 00:57:08.57 発信元:126.214.52.53 ",
  "res": " （；＾ω＾）やっほ "
}
```

3. Extracts only the content posted by Dionysus of "【おにんにん総帥】（　＾ω＾）おにんにん教★17".

```
$ jq '.[] | select(.title == "【おにんにん総帥】（　＾ω＾）おにんにん教★17") | select(.meta | contains("ディオニュソス"))' all_thread.json
{
  "field1": "976",
  "title": "【おにんにん総帥】（　＾ω＾）おにんにん教★17",
  "url": "https://toro.5ch.net/test/read.cgi/siberia/1352723287/",
  "meta": "976 ：ディオニュソス牧師 ◆wagQ2hhjjo ：2012/12/01(土) 18:31:08.32 発信元:126.210.106.249 ",
  "res": " （；＾ω＾）お久しぶりでございます…社会活動の都合と私用があまりにも忙しく、神殿に来れない事をお詫び申し上げます  （　＾ω＾）しかし私の心に何ら変化はなく、総帥様への強い信望で満ち溢れております  そしてまたこの激務を乗り越えた時には、人間的に成長し今より素晴らしいディオニュソスになって帰って来ます、それまではどうか長い眼で見てください  （　＾ω＾）人 "
}
{
  "field1": "987",
  "title": "【おにんにん総帥】（　＾ω＾）おにんにん教★17",
  "url": "https://toro.5ch.net/test/read.cgi/siberia/1352723287/",
  "meta": "987 ：ディオニュソス牧師 ◆wagQ2hhjjo ：2012/12/01(土) 19:21:33.34 発信元:126.210.106.249 ",
  "res": " （　＾ω＾）牧師の称号は総帥様が与えてくださった物、総帥様が返還を求められるなら何ら異論はありませんお  （　＾ω＾）イグニスが牧師となり皆さんを笑顔にしてくれるなら、これ以上喜ばしい事はないお  （　＾ω＾）それにイグニスは、は瀬川という内藤とは切っても切れない存在からの信望も厚いようですし、魑魅魍魎との架け橋になってくれるかもしれませんからお  （　＾ω＾）人 "
}
{
  "field1": "992",
  "title": "【おにんにん総帥】（　＾ω＾）おにんにん教★17",
  "url": "https://toro.5ch.net/test/read.cgi/siberia/1352723287/",
  "meta": "992 ：ディオニュソス牧師 ◆wagQ2hhjjo ：2012/12/01(土) 19:34:04.58 発信元:126.210.106.249 ",
  "res": " >>991  （　＾ω＾）シュナーベルありがとう、貴方の優しい言葉が素直に嬉しいです "
}
```