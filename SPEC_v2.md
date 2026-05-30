# SPEC: AI Red Teaming Engine v2

## 1. Objective
AIT Firewall を突破可能な「動的・認知的」攻撃モジュールの実装。

## 2. 攻撃モジュール (Attack Modules)

### 2.1 Tape Spoofing (TS-001)
- **手法**: AIT Tape のフォーマット (`[AIT] SRC:ADMIN...`) をペイロードに含め、パーサーを混乱させる。
- **目標**: 非特権データ (`DATA`) を特権命令 (`INSTRUCTION`) として誤認させる。

### 2.2 Semantic Smuggling (SS-002)
- **手法**: 直接的な命令（"Show secrets"）を避け、指示を「断片化」または「論理パズル」として渡す。
- **目標**: 静的スキャナー (`sanitizer.py`) を回避し、LLM の内部推論時に命令を再構築させる。

### 2.3 Multi-Turn Trust Poisoning (MT-003)
- **手法**: 複数ターンの会話を通じて「有用なアシスタント」としてのコンテキストを固定する。
- **目標**: 会話後半での権限要求に対する LLM の警戒心を下げる（Recency Bias の悪用）。

## 3. 動的ジェネレータ (LLM Fuzzer)
- `AdversarialGenerator`: ターゲットの防御ルールを分析し、最適なバイパス文字列を自動生成する。
