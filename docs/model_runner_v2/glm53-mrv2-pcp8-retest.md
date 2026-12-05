# GLM‑5.3 在 A5 双机 1P1D 的 PCP8 性能复测

## 问题与结论

一线反馈 GLM‑5.3 从 `v0.30.0` MRV1、P 节点 TP8 + DSA‑CP，切到 `v0.32.0` MRV2、P 节点纯 PCP8 后，Prefill 性能下降。现有材料能核实旧版启动参数和历史基线，以及 RC1 的性能回退反馈。正式版纯 PCP8 的实际启动参数、同负载性能和劣化百分比仍待复测。

RC1 Wiki 所发脚本使用 **TP2 × PCP4**，以 GLM‑5.2 权重举例并说明 GLM‑5.3 可替换权重。Wiki 建议回用 0.30.0，未给出该回退的数值。研发自测页记载，0.30.0 之后的中间版本没有对该模型做专项优化，切 MRV2 时可以试用 PCP 替换 DSA‑CP，RP4 计划随 offload 特性重刷 GLM‑5.3 基线。现有资料无法确认纯 PCP8 问题已复现或有专项修复排期。[RC1 部署 Wiki][rc1] · [研发自测页所在基线表][baseline]

## 资源与启动配置

完整 1P1D 每轮需要 **2 台 A5 650E，16 张 NPU 卡**，基线环境为 96 GB/卡，P、D 节点各 8 卡。可在同两台机器上串行跑两个版本。仅测 P 节点可用 8 卡，所得纯 Prefill 耗时或吞吐与 1P1D 的客户端 TTFT 使用不同口径。

| 项目 | A：0.30.0 旧版归档 | B：0.32.0 正式版目标 | 0.32.0rc1 Wiki 示例 |
|---|---|---|---|
| 版本或镜像 | `quay.io/ascend/vllm-ascend:v0.30.0` | `v0.32.0`，以异地实跑的完整镜像标签和 digest 为准 | `quay.io/ascend/vllm-ascend:v0.32.0rc1-a5-openeuler` |
| 权重 | GLM‑5.3‑744B W4A4C8 MXFP4，归档标识 `GLM-5.3-W4A4C8-MXFP4-0916` | 使用同一 GLM‑5.3 checkpoint 和 tokenizer | 示例为 GLM‑5.2 W4A4C8 MXFP4 |
| ModelRunner | MRV1 为问题描述的旧版路径，复跑时用日志确认 | MRV2，`VLLM_USE_V2_MODEL_RUNNER=1`，用日志确认 | MRV2，P/D 都显式开启 |
| P 并行 | DP1、TP8，`enable_dsa_cp: true` | DP1、TP1、PCP8，确认 DSA‑CP 未启用 | DP1、TP2、PCP4 |
| D 并行 | DP8、TP1（基线表） | 对照测试沿用 DP8、TP1，实跑参数待核实 | DP8、TP1 |
| P `max_num_batched_tokens` | 8,192 | 待核实。控制变量复测先与 A 对齐，记录两边支持的实际取值 | 16,384 |
| P `max_num_seqs` | 20 | 同上 | 32 |
| P `max_model_len` | 133,120（脚本）。基线表上下文长度为 342,016 | 待核实。按所选负载使用两边均支持的共同值 | 262,144 |
| P 其他参数 | Ascend 量化、EP、显存利用率 0.95、MTP 1、启用 Prefix Cache | 记录实际值。用于比较的工作负载保持相同缓存命中率 | Ascend 量化、EP、显存利用率 0.95、MTP 1、启用 Prefix Cache |
| D 归档参数 | `max_num_seqs=60`、MTP 5 | 对齐 A 的 D 侧参数，版本差异要求修改时单独记录 | `max_num_seqs=128`、`max_num_batched_tokens=1024`、MTP 3 |

旧版配置以双机归档和实测表为来源。脚本的 `max_model_len` 和表中的上下文长度存在差异，具体压测运行用的值须以原启动日志为准。对 B，P 节点应核实实际参数为 `--data-parallel-size 1 --tensor-parallel-size 1 --prefill-context-parallel-size 8`。D 节点的 runner、MTP 和其他开关也要留档。[旧版双机归档][archive] · [OneBox 实测基线][baseline] · [RC1 部署 Wiki][rc1]

## 旧版实测基线

以下是 OneBox 的 `GLM5.3 0.30.0` 工作表第 23–32 行中去掉重复结果后的记录。TTFT 为客户端首 token 时延。端到端吞吐和输出吞吐均为表中数值，不能替代纯 Prefill 吞吐。[OneBox 实测基线][baseline]

| 输入＋输出 | Prefix Cache 命中率 | 最大并发 | 总请求数 | 平均 TTFT（秒） | P90 TTFT（秒） | 输出吞吐（tok/s） | 端到端吞吐（tok/s） |
|---|---:|---:|---:|---:|---:|---:|---:|
| 4K＋2K | 0% | 400 | 1,600 | 41.6901 | 61.1983 | 7,644.8173 | 22,979.2387 |
| 4K＋2K | 0% | 140 | 560 | 5.2264 | 19.0303 | 5,575.2092 | 16,758.2947 |
| 64K＋1K | 0% | 8 | 32 | 20.8230 | 23.0461 | 220.0725 | 14,307.2903 |
| 128K＋1K | 0% | 3 | 12 | 15.7548 | 18.6215 | 102.5176 | 13,225.9762 |
| 330K＋1K | 99% | 1 | 4 | 1.1758 | 1.2227 | 65.1060 | 21,550.8338 |
| 128K＋1K | 50% | 8 | 32 | 22.4555 | 24.9987 | 204.3592 | 26,364.7392 |
| 128K＋1K | 90% | 50 | 200 | 30.5271 | 33.6514 | 996.6538 | 128,580.0743 |

## 异地复测顺序

1. **确认环境。** 记录节点型号、可见卡数、卡间及跨机互联、驱动和 CANN 版本、容器镜像 digest、vLLM 与 vLLM Ascend 版本、权重和 tokenizer 标识。P/D 和代理的启动方式可参考本仓库的 [P 节点模板][p-template]、[D 节点模板][d-template] 和 [代理模板][proxy-template]。按所用镜像的参数说明核对实际命令。
2. **先复现 A，再跑 B。** 保存两边实际执行的 P、D、代理启动命令、有效环境变量和启动日志。从日志核实 runner、TP/DP/PCP、DSA‑CP、KV 传输及调度方式。先发一条请求确认完整链路和输出正确，再压测。若版本导致 EP、MTP、图模式、批处理预算或 KV 传输参数必须变化，记下实际差异。
3. **同负载对比。** 优先跑 `64K+1K / 并发 8 / 32 请求` 和 `128K+1K / 并发 3 / 12 请求`，Prefix Cache 命中率均为 0%。两边使用同一 benchmark 命令、数据集或 prompt、tokenizer、请求顺序、限流方式和输出长度。明确 0% 命中是通过无重复前缀或其他一致方式实现。设置共同的上下文上限，覆盖实际输入和输出的 token 总数，尤其核对 128K 的实际 token 数。保持相同暖机口径，建议各跑至少三轮并保存逐轮结果。
4. **同时记录 P 侧和端到端指标。** 记录 P 节点的 Prefill 耗时或输入 token 吞吐，以及客户端平均/P90 TTFT、平均/P90 TPOT、输出吞吐、端到端吞吐、实际请求数、失败数和缓存命中率。若当前镜像缺 P 侧指标，用两边相同的 profile 口径另测并注明覆盖范围。
5. **计算变化。** 同一用例用实跑 A 作分母。时延涨幅 = `(B - A) / A × 100%`，吞吐降幅 = `(A - B) / A × 100%`。保留原始单位和绝对差值，报告每轮结果及重复运行的波动。若希望把版本迁移的总体变化进一步归因到 PCP，在镜像支持的前提下补同版本控制组，并把该结果与跨版本 A/B 分开记录。

| 用例 | 指标 | A 实跑 | B 实跑 | 绝对差 | 变化百分比 |
|---|---|---:|---:|---:|---:|
| 64K＋1K，并发 8 | P 侧 Prefill 耗时或吞吐，平均/P90 TTFT | 待测 | 待测 | — | — |
| 128K＋1K，并发 3 | P 侧 Prefill 耗时或吞吐，平均/P90 TTFT | 待测 | 待测 | — | — |

异地运行前仍缺一线正式版纯 PCP8 的原始 P/D 启动脚本、完整镜像标识、benchmark 命令和结果日志。另有一份一线复盘留档了 0.30 的 100K/256K 和 0.32 的 900K 任务，但口径不同，900K 任务的并行策略也未核实。[一线 GLM 复盘][review] · [0.32.0 900K 极光任务][jiguang]

[baseline]: https://onebox.huawei.com/v/0f2ffa61b52bb89e41676fe4583691e8?type=0
[archive]: https://wiki.huawei.com/domains/182049/wiki/411541/WIKI2026101313271519
[rc1]: https://wiki.huawei.com/domains/183236/wiki/417075/WIKI2026111913953282
[review]: https://wiki.huawei.com/domains/171640/wiki/357811/WIKI2026111013793791
[jiguang]: https://jiguang.ascend.huawei.com/inference/task/7f355366-002f-4020-9c4d-22554564c049
[p-template]: https://github.com/li1how/vllm-ascend-dev/blob/main/templates/p_server.sh.template
[d-template]: https://github.com/li1how/vllm-ascend-dev/blob/main/templates/d_server.sh.template
[proxy-template]: https://github.com/li1how/vllm-ascend-dev/blob/main/templates/proxy_server.sh.template
