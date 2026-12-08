# zmk-config-LalaPadGen2-dya

[ShiniNet/zmk-config-LalaPadGen2](https://github.com/ShiniNet/zmk-config-LalaPadGen2) をもとに、[DYA Studio](https://studio.dya.cormoran.works/) に対応させた LalaPad Gen2 用 ZMK 設定です。

## 元リポジトリからの変更点

- ZMK を DYA Studio（Custom Studio Protocol）対応の fork `cormoran/zmk@main+dya`（Zephyr 4.1）に変更
- ボード名を `seeeduino_xiao_ble` から `xiao_ble//zmk` に変更（ZMK main の命名）
- `zmk-rgbled-widget` を ZMK main 対応の `main` に変更
- `CONFIG_NFCT_PINS_AS_GPIOS` を廃止し、devicetree の `&uicr { nfct-pins-as-gpios; }` に移行
- DYA 拡張モジュールを追加（右手側 = セントラルで有効）
  - Keymap / Macro / Combo: runtime-macro、runtime-combo、input-stream
  - Trackball: runtime-input-processor（左右トラックパッドのカーソル・スクロールを Web から調整。初期値は倍率 1/1 で従来の挙動のまま）
  - Connection: ble-management
  - Settings: settings-rpc
  - 診断: device-info
  - コア: custom-settings、fast-keymap
- DYA Studio からレイヤーを追加できるよう予約レイヤーを 4 つ追加

## 使い方

1. GitHub Actions でビルドされたファームウェアを書き込む（右: `lalapadgen2_right_dya`、左: `lalapadgen2_left_dya`）
2. 右手側を USB で PC につなぎ、Chrome / Edge で <https://studio.dya.cormoran.works/> を開いて接続する
3. BLE で接続する場合（Mac / Windows）
   1. 先に OS の Bluetooth 設定でキーボードをペアリング・接続しておく
   2. システムレイヤー（レイヤー1 と 2 を同時に押した状態）の 2 段目右端にある `&studio_unlock` を押す
   3. DYA Studio で「BLE」を押し、一覧に出た「LalapadGen2」を選ぶ

   ※ `CONFIG_ZMK_STUDIO_LOCKING=y` のため、USB 接続でも DYA Studio からロック解除を求められたら `&studio_unlock` を押してください（操作がないまま 10 分たつと再ロックされます）。

元のファームウェアから切り替えるときは、念のため `settings_reset` を左右に書き込んでから新しいファームウェアを書き込み、左右を再ペアリングしてください。
