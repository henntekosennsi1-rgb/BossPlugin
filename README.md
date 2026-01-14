# BossPlugin - カスタムボスプラグイン

> ⚠️ **α版（アルファ版）** - このプラグインは現在開発中です。バグが存在する可能性があります。

3種類のユニークなボスモブを召喚できるプラグインです。

---

## ボス一覧

### 1. Explosive Boss（ゾンビ）
**HP:** 10,000

- ファイヤーボール攻撃（フェーズで増加: 3→6→9発）
- 防御バリア（90%ダメージ軽減）
- 近距離ノックバック
- ミニオン召喚

### 2. Skeleton Archer（スケルトン）
**HP:** 8,000

- 8連射弓攻撃
- 360度範囲攻撃
- 空からの矢の雨
- 連射モード
- 追尾矢（30%）
- 爆発矢（20%）
- 矢シールド防御

### 3. Venom Broodmother（スパイダー）
**HP:** 1,200

- 毒レベルシステム（最大5）
- 糸フィールド（移動速度低下）
- 毒噴射・毒の霧
- 糸引き寄せ
- 酸攻撃（防具耐久値ダメージ）
- 卵産み（子グモ召喚）
- 天井戦闘（HP70%以下）
- 怒り状態（HP30%以下）

---

## コマンド

| コマンド | 説明 |
|---------|------|
| `/bossspawn zombie [hp]` | Explosive Boss を召喚 |
| `/bossspawn skeleton [hp]` | Skeleton Archer を召喚 |
| `/bossspawn spider [hp]` | Venom Broodmother を召喚 |

---

## 権限

| 権限 | 説明 | デフォルト |
|------|------|-----------|
| `bossplugin.summon` | ボス召喚 | op |

---

## 設定ファイル

- `zombie_boss.yml` - Explosive Boss
- `skeleton_boss.yml` - Skeleton Archer
- `spider_boss.yml` - Venom Broodmother

---

## 動作環境

- Spigot/Paper 1.21.x
- Java 17以上
- 前提プラグインなし

## コミュニティ

**Discord:** https://discord.gg/zYY55dzhjd

## ライセンス

All Rights Reserved
