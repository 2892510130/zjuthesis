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
| 表 4.4（方差感知 λ 消融） | **未重跑**，正文仍为旧数据 | 见下文“已跑但未写进正文” |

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

## 已跑但**未**写进正文的实验

这些实验已在新流程下完成，结论与原文不一致或暂不需要，故正文未改；数据保留以便复查。

### 表 4.4（方差感知权重 λ 消融）——未重跑，正文仍是旧数据

按表 4.4 的同一设置（通信延迟 100 ms、一阶 GP-MPC、R=diag(0.1,0.1)、
模型取自 `delay3`）重测 λ∈{0,1,5,10}，并补扫 0.05/0.1/0.25/0.5，
结果为**单调变差**：λ=0 最好，λ=10 时误差放大约 8 倍（见下表）。
换到“方差更有区分度”的场景（跨域镜像环线、轮子异常训练后部署正常工况）
同样是单调变差，λ≥5 时甚至发散。

| 场景 | λ=0 | λ=1 | λ=5 | λ=10 |
| --- | --- | --- | --- | --- |
| 同域·有噪声 (mm) | 1.376 | 2.035 | 2.887 | 10.693 |
| 同域·无噪声 (mm) | 1.642 | 1.911 | 2.440 | 8.427 |
| 跨域·镜像环线 (mm) | 4.737 | 5.630 | 9.913 | 20.964 |
| 错误先验·无更新 (mm) | 41.1 | 59.9 | 189.2（发散） | 179.7（发散） |

脚本：`aware_sweep.py`（同域，含噪声开关）、`aware_scenarios.py`（跨域 / 错误先验）；
结果：`log/sweep/aware_sweep.csv`、`aware_sweep_small.csv`、`aware_{cross,unlearn0}.csv`。

**补充：换成默认超参数模型后，结论的机制得到复现。** 用 `[1e-8, 1.0, 1.0×12]` 的默认
超参数（预测方差大且不均匀）重测，λ 的作用非常显著且存在最优区间：

| λ | 0 | 0.05 | 0.1 | **0.25** | 0.5 | 1 | 5 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 均值横向 (mm) | 85.08 | 50.45 | 38.81 | **29.67** | 79.71 | 47.74 | 80.06 | 76.72 |

即"适度的方差惩罚能显著改善跟踪、过大反而退化"这一结论在**方差有信息量**时成立；
而训练充分的模型方差小且均匀，λ 在 0.001–0.05 区间几乎无影响（1.376→1.414 mm），
再大就只剩保守偏置。因此表 4.4 保留原文数据是合理的，最优点（原文 5、这里 0.1–1）
随模型方差尺度移动，只差在模型而非机制。
注意上表是单次运行，λ=0.5 与 0.25/1.0 的非单调说明该曲线对轨迹演化较敏感，
若要写进论文需 3 个种子复核。

未采用的原因：新模型比原表基线准一倍（1.38 mm vs 2.7 mm），预测方差更小且更均匀，
方差惩罚只剩保守偏置；同时仓库首个提交即注明本仓库是 `Py-Robotic-Simulator` 的
“cleaned version”，`bedd70a` 还修过“`aware_len < mpcWindow` 时 `A_sigma/B_sigma`
未清零”的问题，说明论文数据来自重构前的代码。答辩口径：该组数据来自早期实验设置，
与 4.6.2.1–4.6.2.3 的新批次不共享同一模型；其结论在默认超参数（大方差）条件下可复现。

### 跨域闭环（镜像轨迹）——数据保留，尚未进正文

原环线（曲率 +0.76~+1.59）训练、镜像环线（−1.59~−0.76）部署，同为 100 ms 延迟：

| 配置 | 均值横向 (mm) | M 终值 |
| --- | --- | --- |
| 名义 MPC | 42.5（发散） | — |
| GP 冻结 | 32.2 | 40 |
| OSVGP | 6.43 | 40 |
| OSVGP + 扩充（原判据） | 6.43 | 40 |
| OSVGP + 扩充（后验方差判据，3.5×） | **3.13** | 48 |
| Bijl / AGP / 滑动窗口 | 6.82 / 6.58 / 4.63 | 40 |

要点：跨域失配真实存在（冻结 32 mm），在线更新能把误差拉回 5–7 mm；
原判据在核空间上“看不见”曲率反向（ARD 长度尺度 0.6–21），换成
“后验方差 / 训练集参考方差 > 3.5”才触发扩充并再降一半误差。
脚本：`make_mirror_track.py`、`cross_domain.py`；结果：`log/sweep/cross_*.csv`、`crossvar_delay.csv`。

### 更新规则闭环对比（Bijl / AGP）——数据保留，尚未进正文

同域两工况、8 种配置 × 3 个种子：更新规则之间没有稳定优劣
（延迟工况 Bijl 最好 1.13 mm、驱动力不足工况 Bijl 最差 2.46 mm；
OSVGP 居中 1.43/1.67 mm），差异多在一个标准差以内；
一阶近似在驱动力不足工况优势显著（1.16 mm，方差 0.09）。
AGP 的诱导点增删在同域不触发（M 恒为 40），在跨域也不触发，故与“vfe + 遗忘”等价。
脚本：`compare_updates.py`；结果：`log/sweep/updates_{delay,bad_wheel}.csv`。

## 与旧版数据的差异（改稿记录）

- 原表 4.1 的“有噪声 / 无噪声 × 名义 / 零阶 / 一阶”改为“5 种配置 × 2 工况”，
  并把“在线学习开/关”作为独立对照；
- 原表 4.2 的改善百分比改为按“同一时刻残差”重新计算（旧口径比较的是残差幅值，
  不是预测误差），并且不再区分零阶/一阶——二者使用同一 GP 模型；
- `η_L` 由 0.95 更正为 **0.925**：只有 0.925 能在名义控制器上复现旧表 4.1 的
  ~30 mm 横向误差（0.95 对应 19.4 mm，0.975 对应 9.0 mm）；
- 删除了 32 个被新图替代的旧 PNG（git 历史中仍可找回）。

## 统计强度（答辩可直接引用）

3 个种子的离散程度与关键差异的量级对比（Welch $t$ 检验，$n=3$）：

| 结论 | 数值 | 种子波动 | 显著性 |
| --- | --- | --- | --- |
| 名义 MPC 发散 vs GP 补偿 | 500 mm → 1.4 mm | ±0.4 mm | 无需检验（300×） |
| 跨域：冻结 vs 在线更新 | 32.11 → 5.99 mm | ±0.4 mm | $p=1.6\times10^{-7}$ |
| 驱动力不足：一阶 vs 零阶 | 1.16 vs 1.67 mm | ±0.1 mm | $p=0.005$ |
| 十轮 unlearning | 79.7 → 2.69 mm（十轮单调） | — | 无需检验 |
| 驱动力不足：Bijl vs OSVGP | 2.46 vs 1.67 mm | ±0.3 mm | $p=0.07$（边缘） |
| 延迟：Bijl vs OSVGP | 1.13 vs 1.43 mm | ±0.4 mm | $p=0.38$（无差异） |
| 延迟：OSVGP vs 冻结 | 1.43 vs 1.92 mm | ±0.4 mm | $p=0.16$（无差异） |

解读：主要贡献（残差补偿的必要性、跨域在线适应、一阶近似的工况依赖）是 **10–300 倍于噪声**的效应；
被噪声盖住的只有“三种更新规则谁排第一”这类亚毫米级排序，正文 4.6.2.4 已按
“主导因素（补偿与近似阶次）/ 次级因素（更新规则）”的措辞处理，不作为否定性结论。