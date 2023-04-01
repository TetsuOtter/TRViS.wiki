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

## Train

## Timetable Row
