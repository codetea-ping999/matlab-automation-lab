# MATLAB Automation Lab

Compare quarter-car suspension settings in Simulink. One MATLAB command builds the model, runs each CSV case and reports which limits were exceeded.

サスペンションの設定を変えたとき、車体の加速度とサスペンションの変位がどう変わるかを比較します。MATLAB のコマンドひとつで、1輪分のモデル生成から条件別の判定まで実行できます。

![Quarter-car spring and damper, parameter sweep and two peak limits](suspension-flow.svg)

*Original schematic with illustrative curves / 模式図と架空の波形です。シミュレーションの実測結果ではありません。*

## Quick start / 最短実行

Open the repository root in MATLAB with Simulink installed. Version 0.1 requires neither Report Generator nor Parallel Computing Toolbox.

Simulink を導入した MATLAB でリポジトリ直下を現在のフォルダーにします。v0.1 では Report Generator と Parallel Computing Toolbox は不要です。

> **Save your work first.** The builder closes a loaded `quarter_car` model without saving changes. Copy any outputs you want to keep before rerunning.
>
> **実行前に保存してください。** 開いている同名の `quarter_car` モデルは変更を保存せずに閉じられます。前回の出力を残す場合は別の場所にコピーしてください。

```matlab
run_all
```

## Read the results / 結果の見方

1. **Inputs / 入力** — Each row of [parameters.csv](configs/parameters.csv) defines a case. ばね定数や減衰係数などの条件を1行ずつ指定します。
2. **Model / モデル** — MATLAB builds `models/quarter_car.slx` from [source](scripts/build_quarter_car_model.m). モデルを変更する場合は生成元のスクリプトを確認します。
3. **Outputs / 出力** — Start with `results/report.md` for the ranking and PASS/FAIL counts. Use `results/results.csv` for further analysis. レポートで順位と合否件数を確認し、数値の比較には CSV を使います。

**What passes?** Both peak body acceleration and peak suspension travel must be at or below their respective limits. RMS acceleration and tire deflection are reported separately.

**合格条件**は、車体加速度とサスペンション変位のピークが両方とも設定上限以下であることです。加速度の実効値とタイヤ変形量は合否に使いません。判定はモデル内の設定条件に限られます。

The illustrated curves have not been validated against a vehicle. 実車との一致は未検証です。

## Test / 単体テスト

```matlab
addpath("scripts")
results = runtests("tests");
assertSuccess(results)
```

## Repository layout

```text
matlab-automation-lab/
├── configs/
│   └── parameters.csv
├── scripts/
│   ├── build_quarter_car_model.m
│   ├── calculate_kpis.m
│   ├── evaluate_requirements.m
│   ├── generate_report.m
│   ├── load_parameters.m
│   ├── quarter_car_matrices.m
│   └── run_parameter_sweep.m
├── tests/
├── run_all.m
├── AGENTS.md
└── README.md
```

## KPIs

For each parameter set, v0.1 calculates:

- peak absolute sprung-mass acceleration `[m/s^2]`
- RMS sprung-mass acceleration `[m/s^2]`
- peak absolute suspension travel `[mm]`
- peak absolute tire deflection `[mm]`

PASS/FAIL is determined from the acceleration and suspension-travel limits in `configs/parameters.csv`.

## Next steps

- Simulink Test regression harness
- Model Advisor quality gate
- parallel parameter sweeps with `parsim`
- HTML/PDF reporting
- GitHub Actions / self-hosted MATLAB CI
