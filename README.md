# trc_telemetry

車体状態の集約：推定位置・方位、走行モード、GNSS の診断などを /telemetry/state（地上局へ送る元）にまとめる

鳥取ローバーチャレンジ 2027 のローバーのソフトの 1 機能（ROS 2 Jazzy）。機能の分け方とトピック名は、ハード担当の設計資料（TRC2027_Doc の ros2-topics.md）に合わせている。
ワークスペースのそろえ方・ほかの機能とのつなぎ方（I/F 表）・試験の回し方は [trc2027-rover](https://github.com/Richiesss/trc2027-rover) を参照。

- ほかの機能とは**トピックだけ**でつなぐ（ほかの機能のファイルを import しない。`trc_msgs` だけ可、テストは `trc_sim` も可）
- トピック名・型を変えるときは、先に trc2027-rover の `docs/interface.md` を直す
