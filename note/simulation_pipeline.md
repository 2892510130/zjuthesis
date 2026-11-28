# 4.6.2 节仿真数据的来源与复现

4.6.2 节的数字、表格与插图均由 `Code/GPRController` 仓库的 `play/` 脚本生成，
不使用 C++ 实现，也不使用旧版 `Graduate_Data` 的代码。

## 对应关系

| 论文位置 | 生成脚本 | 产物 |
| --- | --- | --- |
| 表 4.1（在线学习消融与跟踪精度） | `pipeline_sweep.py` | `log/sweep/{delay3,bad_wheel925}_ablation.csv` |
| 图 4.3 / 4.4（延迟工况轨迹、误差） | `dump_trajectories.py` + `make_figures.py` | `figure/gpmpc/sim_traj_delay.pdf`、`sim_err_delay.pdf` |
| 图 4.6 / 4.7（驱动力不足工况轨迹、误差） | 同上 | `sim_traj_badwheel.pdf`、`sim_err_badwheel.pdf` |
| 表 4.2（残差预测误差） | `eval_residual.py` | `log/sweep/residual_{delay,bad_wheel}.csv` |
| 图 4.5 / 4.8（残差预测对比） | `eval_residual.py` | `figure/gpmpc/sim_residual_{delay,badwheel}.pdf` |
| 表 4.3、图 4.9（在线学习/十轮自适应） | `unlearn_rounds.py` | `log/sweep/ul_rounds.csv`；`figure/gpmpc/{lateral,heading}_error.pdf` |

## 复现命令

```bash
cd <repo>/GPRController
conda activate ai

python -m play.pipeline_sweep --scenario delay      --tag delay3       --repeats 3
python -m play.pipeline_sweep --scenario bad_wheel  --tag bad_wheel925 --wheel-left 0.925 --repeats 3

python -m play.dump_trajectories --scenario delay     --tag delay3
python -m play.dump_trajectories --scenario bad_wheel --tag bad_wheel925

python -m play.make_figures --outdir ../zjuthesis/figure/gpmpc

python -m play.eval_residual --scenario delay     --params-tag delay3       --figure-dir ../zjuthesis/figure/gpmpc
python -m play.eval_residual --scenario bad_wheel --params-tag bad_wheel925 --figure-dir ../zjuthesis/figure/gpmpc

# 4.6.2.3 在线学习（十轮、四类配置；第 0 轮 fit 不更新，第 1 轮起 read + 变分更新）
python -m play.unlearn_rounds --rounds 10 --figure-dir ../zjuthesis/figure/gpmpc
```

详细说明见 `GPRController/play/SWEEP.md`。

## 与旧版数据的差异（改稿记录）

- 原表 4.1 的“有噪声 / 无噪声 × 名义 / 零阶 / 一阶”改为“5 种配置 × 2 工况”，
  并把“在线学习开/关”作为独立对照；
- 原表 4.2 的改善百分比改为按“同一时刻残差”重新计算（旧口径比较的是残差幅值，
  不是预测误差），并且不再区分零阶/一阶——二者共享同一 GP 后验，预测精度相同；
- `η_L` 由 0.95 更正为 **0.925**：只有 0.925 能在名义控制器上复现旧表 4.1 的
  ~30 mm 横向误差（0.95 对应 19.4 mm，0.975 对应 9.0 mm）；
- 删除了 32 个被新图替代的旧 PNG（git 历史中仍可找回）。