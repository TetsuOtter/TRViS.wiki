v0.1.0-28 (2023/04/01リリース) より、TRViSへの時刻データ入力方法として、JSON形式が新規に追加されました。 (SQLite3形式も引き続き使用可能ですし、大規模なデータ作成の場合はSQLite3の方が楽です)

このページでは、JSON形式データのフォーマットについて解説します。

## Schema一覧

|Name|URL|
|---:|:---|
|DB|https://trvis.t0r.dev/json/v1/db.schema.json|
|Work Group|https://trvis.t0r.dev/json/v1/work_group.schema.json|
|Work|https://trvis.t0r.dev/json/v1/work.schema.json|
|Train|https://trvis.t0r.dev/json/v1/train.schema.json|
|Timetable Row|https://trvis.t0r.dev/json/v1/timetable_row.schema.json|

## 全体の構造について

JSON形式データでは、その特性を活かして階層構造を採用しています。
また、なるべく書きやすいよう、データの参照構造は排除しています。 (参照を排除した結果、同じ内容を色々なところに書く必要がありますが、どうせ単なるテキストなので、頑張ってコピペして下さい)

### 構造イメージ

```
(root)
|-- Work Group (Array)
  |-- Name
  |-- DBVersion
  |-- Works (Array)
    |-- Name
    |-- AffectDate
    |-- AffixContentType
    |-- AffixContent
    |-- Remarks
    |-- HasETrainTimetable
    |-- ETrainTimetableContentType
    |-- ETrainTimetableContent
    |-- Trains (Array)
      |-- TrainNumber
      |-- MaxSpeed
      |-- SpeedType
      |-- NominalTractiveCapacity
      |-- CarCount
      |-- Destination
      |-- BeginRemarks
      |-- AfterRemarks
      |-- Remarks
      |-- BeforeDeparture
      |-- TrainInfo
      |-- Direction
      |-- WorkType
      |-- AfterArrive
      |-- BeforeDeparture_OnStationTrackCol
      |-- AfterArrive_OnStationTrackCol
      |-- DayCount
      |-- IsRideOnMoving
      |-- Color
      |-- TimetableRows (Array)
        |-- StationName
        |-- Location_m
        |-- Longtitude_deg
        |-- Latitude_deg
        |-- OnStationDetectRadius_m
        |-- FullName
        |-- RecordType
        |-- TrackName
        |-- DriveTime_MM
        |-- DriveTime_SS
        |-- IsOperationOnlyStop
        |-- IsPass
        |-- HasBracket
        |-- IsLastStop
        |-- Arrive
        |-- Departure
        |-- RunInLimit
        |-- RunOutLimit
        |-- Remarks
        |-- MarkerColor
        |-- MarkerText
        |-- WorkType
```

### サンプル

https://github.com/TetsuOtter/TRViS/blob/main/TRViS.IO.Tests/Resources/db.sample.json

## Work Group

乗務員区など、複数行路のまとまりとなるものです。

一つのJSONファイルに複数のWork Groupを含めることができます。  
一つのWork Groupに対して、複数のWorkを含めることができます。  
(一つのWorkは、複数のWork Groupに所属することはできません)  

- `Name`  
  Work Groupの名前です。文字列型で、1文字以上である必要があります。  
  このプロパティは**省略できません**。
- `DBVersion`  
  データベース構造のバージョンを表す数字です。整数値で、通常は1以上です。  
  このプロパティは省略可能です。
- `Works`  
  このWork Groupに所属する[Work](#Work)の配列です。  
  このプロパティは**省略できません**。

## Work

一つの行路 (仕業) を表すデータです。

一つのWork Groupに複数のWorkを含めることができます。  
一つのWorkに対して、複数のTrainを含めることができます。  
(一つのWorkは、複数のWork Groupに所属することはできません)  
(一つのTrainは、複数のWorkに所属することはできません)

- `Name` (例: `臨B123行路`)  
  このWorkの名前です。文字列型で、1文字以上である必要があります。  
  このプロパティは**省略できません**。
- `AffectDate` (例: `20230901`)  
  この行路の施行日です。文字列型で、`YYYYMMDD` (年4桁 月2桁 日2桁) という形である必要があります。  
  このプロパティは省略可能です。省略した場合、このファイルを開いた日付、またはそこから計算される適切な日付が表示されます。
- `AffixContentType`  
  この行路の「行路添付」タブに表示する内容のデータ型です。実装準備中につき、このプロパティは使用できません。  
  このプロパティは省略可能です。省略した場合の動作はまだ決めていません。
- `AffixContent`  
  この行路の「行路添付」タブに表示する内容です。実装準備中につき、このプロパティは使用できません。  
  このプロパティは省略可能です。省略した場合、「行路添付」タブでは何も表示されません。
- `Remarks`  
  この行路の「ハコ」タブ内の「注意事項」に表示する内容です。Plain Text、またはHTML形式の文字列を使用できます。  
  このプロパティは省略可能です。省略した場合、「ハコ」タブの「注意事項」では何も表示されません。
- `HasETrainTimetable`  
  この行路に「E電時刻表」が存在するかを設定します。boolean型で設定します。なお、実装準備中につき、`true` に設定しても効果はありません。  
  このプロパティは省略可能です。省略した場合、`false` が設定されたものとして扱われます。
- `ETrainTimetableContentType`  
  この行路のE電時刻表に表示する内容のデータ型です。実装準備中につき、このプロパティは使用できません。  
  このプロパティは、`HasETrainTimetable` が `true` の場合にのみ使用されます。  
  このプロパティは省略可能です。省略した場合、自動生成されたE電時刻表が使用されます。
- `ETrainTimetableContent`  
  この行路のE電時刻表に表示する内容です。実装準備中につき、このプロパティは使用できません。  
  このプロパティは、`HasETrainTimetable` が `true` の場合にのみ使用されます。  
  このプロパティは省略可能です。省略した場合、自動生成されたE電時刻表が使用されます。
- `Trains`  
  この行路に属する[Train](#Train)の配列です。  
  このプロパティは**省略できません**。

## Train

一つの列車を表すデータです。

一つのWorkに対して、複数のTrainを含めることができます。  
一つのTrainに対して、複数のTimetableRowを含めることができます。  
(一つのTrainは、複数のWorkに所属することはできません)  
(一つのTimetableRowは、複数のTrainに所属することはできません)

- `TrainNumber`  (例: `試1234M`)  
  列車番号です。文字列型で、1文字以上である必要があります。  
  このプロパティは **省略できません**。
- `MaxSpeed`  
  「最高速度(km/h)」欄に表示する内容です。  
  このプロパティは省略可能です。省略した場合、「最高速度」欄には何も表示されません。
- `SpeedType`  
  「速度種別」欄に表示する内容です。  
  このプロパティは省略可能です。省略した場合、「速度種別」欄には何も表示されません。
- `NominalTractiveCapacity`  
  「けん引定数」欄に表示する内容です。  
  このプロパティは省略可能です。省略した場合、「けん引定数」欄には何も表示されません。
- `CarCount`  
  両数表示に表示する内容です。数値型で、0以上である必要があります。  
  このプロパティは省略可能です。省略した場合、または0以下である場合、両数表示が非表示になります。
- `Destination`  
  この列車の行き先として表示する内容です。このTrainを担当する乗務員がこの列車の終着駅まで乗務しない場合に設定します。  
  文字列型で、4文字以下である必要があります。  
  このプロパティは省略可能です。省略した場合、この列車の行き先は表示されません。
- `BeginRemarks` (例: `(1234Mから)\n(折返し乗継)`)  
  時刻表エリアの直上あたりに表示される内容です。文字列型で、HTMLを使用できます。  
  このプロパティは省略可能です。省略した場合、この部分には何も表示されません。
- `AfterRemarks` (例: `(乗継)`)  
  この列車での乗務終了駅の直下あたりに表示される内容です。文字列型で、HTMLを使用できます。  
  このプロパティは省略可能です。省略した場合、この部分には何も表示されません。
- `Remarks`  
  「時刻表」タブの「注意事項」に表示する内容です。文字列型で、HTMLを使用できます。  
  このプロパティは省略可能です。省略した場合、「時刻表」タブの「注意事項」内には何も表示されません。
- `BeforeDeparture`
  「発前」に表示する内容です。文字列型で、HTMLを使用できます。  
  このプロパティは省略可能です。省略した場合、この部分には何も表示されません。
- `TrainInfo`  (例: `車掌省略`)  
  「発前」の上の欄に表示する内容です。文字列型で、HTMLを使用できます。
  このプロパティは省略可能です。省略した場合、この部分には何も表示されません。
- `Direction`  
  この列車の進行方向です。数値型で、`1` または `-1` を指定します。  
  `1` (0以上の値) を指定した場合、距離程が増加する方向、つまり下り列車となります。  
  `-1` (0未満の値) を指定した場合、距離程が減少する方向、つまり上り列車となります。  
  このプロパティは**省略できません**。
- ~~`WorkType`~~  
  間違えて作成してしまったプロパティです。このプロパティは設定する必要がありません。
- `AfterArrive`  
  「着後」に表示する内容です。文字列型で、HTMLを使用できます。
  このプロパティは省略可能です。省略した場合、「着後」は非表示になります。
- ~~`BeforeDeparture_OnStationTrackCol`~~  
  「発前」の着発番線あたりに表示される内容です。  
  紙の時刻表時代にあわせて作成しましたが、実際は着発番線あたりに表示されるわけではなさそうなので、将来のリリースで削除する予定です。  
  このプロパティは設定する必要がありません。
- ~~`AfterArrive_OnStationTrackCol`~~  
  「着後」の着発番線あたりに表示される内容です。  
  紙の時刻表時代にあわせて作成しましたが、実際は着発番線あたりに表示されるわけではなさそうなので、将来のリリースで削除する予定です。  
  このプロパティは設定する必要がありません。
- `DayCount`  
  この列車に乗務するのが、乗務開始から数えて何日目かを設定します。 泊まり勤務になる際に利用します。  
  数値型で、`0` で初日、 `1` で明け (2日目) を表します。  
  このプロパティは省略可能です。省略した場合、`0` が設定されたものとして取り扱います。
- `IsRideOnMoving`  
  便乗かどうかを設定します。bool型で、便乗の場合に `true` を設定します。  
  このプロパティは省略可能です。省略した場合、`false` が設定されたものとして取り扱います。
- `Color` (例: `#000000`)  
  E電時刻表を自動生成する際に、この列車の色として使用する色です。  
  将来のリリースで使用する予定のプロパティであり、現在は設定する必要がありません。  
  このプロパティは省略可能です。省略した場合、デフォルトの色が使用されます。
- TimetableRows  
  このTrainに属する、[TimetableRow(時刻表の各行を表すデータ)](#TimetableRow)群です。  
  このプロパティは**省略できません**。

## Timetable Row
