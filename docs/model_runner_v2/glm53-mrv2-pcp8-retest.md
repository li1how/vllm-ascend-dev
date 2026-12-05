# GLM‑5.3 在 A5 双机 1P1D 的 PCP8 性能复测

## 问题与结论

一线反馈 GLM‑5.3 从 `v0.30.0` MRV1、P 节点 TP8 + DSA‑CP，切到 `v0.32.0` MRV2、P 节点纯 PCP8 后，Prefill 性能下降。现有材料能核实旧版启动参数和历史基线，以及 RC1 的性能回退反馈。正式版纯 PCP8 的实际启动参数、同负载性能和劣化百分比仍待复测。

最初需要确认是否已经感知或复现回退、劣化多少，以及有没有修复计划。当前环境没有可用的双机资源，本次交接只整理材料和复测方案，未运行模型或压测。异地先确认一线实跑拓扑，再产出两版的同口径数据。

## 已读材料的有效信息

| 材料 | 已核实的信息 | 能回答的问题 |
|---|---|---|
| 《一体机性能基线表_26.2》，工作表 `GLM5.3 0.30.0`，第 23–32 行 | A5 双机 650E，16 卡，W4A4C8，PD 分离，P 为 DP1 × TP8，D 为 DP8 × TP1。表内有上下文、缓存命中率、总请求、并发、TTFT、TPOT 和吞吐 | 提供旧版历史数值。表内未登记 0.32.0 纯 PCP8 的同条件结果 |
| 《GLM5.3-744B-W4A4C8 650E双机分离》 | P 节点启动脚本使用 GLM‑5.3 MXFP4 权重、TP8 和 `enable_dsa_cp: true`。归档脚本的上下文上限与基线表不同 | 确认旧版 P 节点并行方案，逐次实跑的完整启动参数仍以日志为准 |
| 《GLM5.3&&GLM5.2 · 双机1P1D · 650E · v0.32.0rc1》 | 明确记载 RC1 性能低于 0.30.0，建议回用 0.30.0。脚本示例开启 MRV2，P 为 DP1 × TP2 × PCP4，D 为 DP8 × TP1。示例加载 GLM‑5.2 权重，页面说明 GLM‑5.3 可替换权重。正文没有两版的性能数字，页面没有评论 | 确认 RC1 有回退反馈。正式版纯 PCP8 的拓扑和劣化幅度仍待核实 |
| 基线表的 `0.30.0之后版本研发自测` 工作表 | 中间版本没有针对 GLM‑5.3 做专项优化。切 MRV2 可试用 PCP 替换 DSA‑CP。计划随 RP4 的 offload 特性统一重刷 GLM‑5.3 性能基线 | 确认有基线刷新计划。资料中未找到该回退的专项修复排期 |
| 《招行GLM测试复盘总结》 | GLM‑5.3 留档里，100K/256K 基于 0.30，900K 基于 0.32。复盘提到 runner 交接期存在 PCP 与 DSA‑CP 合并后不可用的问题，部分压测结果波动可达 10%。记录中的调优还涉及大 EP、P 侧 PP、D 侧 DP64 × TP1 和池化等配置 | 有一线版本切换背景。两组序列长度和调优条件不同，900K 任务的 P/D 实际参数仍未核实 |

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

旧版 P 脚本的 additional config 还开启了 CPU binding、FlashComm1、共享专家多流重叠以及 recompute scheduler。可见的旧版和 RC1 D 脚本都使用 `lmhead_tensor_parallel_size=8`。RC1 D 额外启用了 `enable_mlapo`，显存利用率为 0.95。RC1 的 P/D 均启用 EP 和 Prefix Cache，MTP 配置分别为 1 和 3，归档旧版分别为 1 和 5。

旧版脚本的 `max_model_len` 和基线表中的上下文长度存在差异，逐次压测用的值须以原启动日志为准。对 B，P 节点应核实实际参数为 `--data-parallel-size 1 --tensor-parallel-size 1 --prefill-context-parallel-size 8`。D 节点的 runner、MTP 和其他开关也要留档。

## 旧版实测基线

以下是 `GLM5.3 0.30.0` 工作表第 23–32 行去掉重复结果后的记录。TTFT 为客户端首 token 时延。端到端吞吐和输出吞吐均为表中数值，不能替代纯 Prefill 吞吐。

| 输入＋输出 | Prefix Cache 命中率 | 最大并发 | 总请求数 | 平均 TTFT（秒） | P90 TTFT（秒） | 输出吞吐（tok/s） | 端到端吞吐（tok/s） |
|---|---:|---:|---:|---:|---:|---:|---:|
| 4K＋2K | 0% | 400 | 1,600 | 41.6901 | 61.1983 | 7,644.8173 | 22,979.2387 |
| 4K＋2K | 0% | 140 | 560 | 5.2264 | 19.0303 | 5,575.2092 | 16,758.2947 |
| 64K＋1K | 0% | 8 | 32 | 20.8230 | 23.0461 | 220.0725 | 14,307.2903 |
| 128K＋1K | 0% | 3 | 12 | 15.7548 | 18.6215 | 102.5176 | 13,225.9762 |
| 330K＋1K | 99% | 1 | 4 | 1.1758 | 1.2227 | 65.1060 | 21,550.8338 |
| 128K＋1K | 50% | 8 | 32 | 22.4555 | 24.9987 | 204.3592 | 26,364.7392 |
| 128K＋1K | 90% | 50 | 200 | 30.5271 | 33.6514 | 996.6538 | 128,580.0743 |

优先复测的两组历史平均 TPOT 分别为 12.6 ms 和 11.6 ms，表内的 TPOT SLO P90 分别为 14.6 ms 和 12.6 ms。历史系统吞吐分别为 0.2149 和 0.1001 req/s。这两个观测值用于核对结果，原压测的请求发送速率和到达模式未找到。

## 启动时应传入的参数

以下是可直接加入各节点现有启动命令的参数片段。两版均需补入目标容器已验证的权重挂载、服务端口、网络及 KV 传输配置。参数片段分别来自旧版归档和新版复测目标，正式版一线原命令待补。

| 节点 | 环境和参数 |
|---|---|
| A / P（旧版归档） | `--data-parallel-size 1 --tensor-parallel-size 8 --max-model-len 133120 --max-num-batched-tokens 8192 --max-num-seqs 20 --gpu-memory-utilization 0.95 --quantization ascend --enable-expert-parallel --enable-prefix-caching`。在 additional config 中设置 `"enable_dsa_cp": true`。用日志确认 MRV1 |
| A / D（已核实部分） | `--data-parallel-size 8 --tensor-parallel-size 1 --max-num-seqs 60`，使用 Ascend 量化、EP 和 MTP 5。保留实际 D 侧 token 预算与 KV 配置 |
| B / P（正式版复测目标） | `VLLM_USE_V2_MODEL_RUNNER=1`，`--data-parallel-size 1 --tensor-parallel-size 1 --prefill-context-parallel-size 8`。确保有效配置未启用 DSA‑CP。第一轮优先沿用 A 的 token 预算、并发上限、量化、EP 和 MTP，取两版共同支持的值 |
| B / D（复测建议） | 保持 `--data-parallel-size 8 --tensor-parallel-size 1` 和与 A 一致的工作负载及调优参数。记录正式版实际 runner、MTP、批处理预算及版本要求造成的差异 |

仓库的 PD 模板使用 `MooncakeConnectorV1`，P 为 `kv_producer`、D 为 `kv_consumer`，KV buffer 设备为 NPU，示例 KV 端口为 P 的 37230 和 D 的 37240。模板的 DP/TP 值是占位，须按各端实际拓扑和镜像支持的 schema 填写。PCP8 需要用正式版对应的 connector 配置做一次短请求验证。两端先从各自实际数据面网卡设置 `HCCL_IF_IP`、`HCCL_SOCKET_IFNAME` 和其他镜像要求的网卡变量，再核对 P/D 可达和传输日志。

如镜像带了相同的负载均衡代理示例，可用以下方式接入 P/D。示例端口须和实际服务一致，典型 P/D 服务端口分别为 3723、3724。

```bash
# P_HOST、D_HOST 填异地 P/D 的可达地址
python3 vllm-ascend/examples/disaggregated_prefill_v1/load_balance_proxy_server_example.py \
  --host 0.0.0.0 --port 2723 --workers 1 \
  --prefiller-hosts "$P_HOST" --prefiller-ports 3723 \
  --decoder-hosts "$D_HOST" --decoder-ports 3724
```

## 可复制的对照压测命令

这是新复测用的合成负载，历史 benchmark 原命令未归档。客户端固定用一套 vLLM CLI 和 tokenizer 跑 A/B 两边。脚本中的 `MODEL_ID` 填代理后端实际提供的模型名，`TOKENIZER_DIR` 填本地同一份 tokenizer，`PROXY_HOST` 填对照服务的代理地址。默认示例按 1K=1,024 token 生成。如原用例定义为十进制长度或有不同的到达模式，两边统一调整并记录。

```bash
set -euo pipefail
: "${CASE:?Set CASE to A or B}"
: "${ROUND:?Set ROUND to the run number}"
: "${MODEL_ID:?Set the served model name}"
: "${TOKENIZER_DIR:?Set the shared tokenizer path}"
: "${PROXY_HOST:?Set the test proxy address}"

result_dir="benchmark-outputs/glm53-pcp8/$CASE/round-$ROUND"
mkdir -p "$result_dir"

run_case() {
  local input_tokens="$1" concurrency="$2" requests="$3"
  local case_name="${input_tokens}-1024-c${concurrency}"
  vllm bench serve \
    --backend openai --endpoint /v1/completions \
    --host "$PROXY_HOST" --port "${PROXY_PORT:-2723}" \
    --model "$MODEL_ID" --tokenizer "$TOKENIZER_DIR" \
    --dataset-name random --seed 53 --random-range-ratio 0 \
    --random-input-len "$input_tokens" --random-output-len 1024 \
    --num-prompts "$requests" --max-concurrency "$concurrency" \
    --request-rate inf --ignore-eos \
    --percentile-metrics ttft,tpot --metric-percentiles 90 \
    --save-result --result-dir "$result_dir" --result-filename "$case_name.json" \
    2>&1 | tee "$result_dir/$case_name.log"
}

run_case 65536 8 32
run_case 131072 3 12
```

两边使用同样方式单独暖机，正式请求使用不同前缀并核对实际 Prefix Cache 命中率。若代理路由使用 chat API，统一改用 `openai-chat` 后端及 `/v1/chat/completions`，并记录套用 chat template 后的实际 token 数。合成压测的数值与历史基线差距较大时，先核实负载生成、排队模式和 token 长度，再判断是否复现。

## 异地复测顺序

1. **确认环境。** 记录节点型号、可见卡数、卡间及跨机互联、驱动和 CANN 版本、容器镜像 digest、vLLM 与 vLLM Ascend 版本、权重和 tokenizer 标识。P/D 和代理的启动方式可参考本仓库的 P 节点模板（`templates/p_server.sh.template`）、D 节点模板（`templates/d_server.sh.template`） 和 代理模板（`templates/proxy_server.sh.template`）。按所用镜像的参数说明核对实际命令。
2. **先复现 A，再跑 B。** 保存两边实际执行的 P、D、代理启动命令、有效环境变量和启动日志。从日志核实 runner、TP/DP/PCP、DSA‑CP、KV 传输及调度方式。先发一条请求确认完整链路和输出正确，再压测。若版本导致 EP、MTP、图模式、批处理预算或 KV 传输参数必须变化，记下实际差异。
3. **同负载对比。** 优先跑 `64K+1K / 并发 8 / 32 请求` 和 `128K+1K / 并发 3 / 12 请求`，Prefix Cache 命中率均为 0%。两边使用同一 benchmark 命令、数据集或 prompt、tokenizer、请求顺序、限流方式和输出长度。明确 0% 命中是通过无重复前缀或其他一致方式实现。设置共同的上下文上限，覆盖实际输入和输出的 token 总数，尤其核对 128K 的实际 token 数。保持相同暖机口径，建议各跑至少三轮并保存逐轮结果。
4. **同时记录 P 侧和端到端指标。** 记录 P 节点的 Prefill 耗时或输入 token 吞吐，以及客户端平均/P90 TTFT、平均/P90 TPOT、输出吞吐、端到端吞吐、实际请求数、失败数和缓存命中率。若当前镜像缺 P 侧指标，用两边相同的 profile 口径另测并注明覆盖范围。
5. **计算变化。** 同一用例用实跑 A 作分母。时延涨幅 = `(B - A) / A × 100%`，吞吐降幅 = `(A - B) / A × 100%`。保留原始单位和绝对差值，报告每轮结果及重复运行的波动。若希望把版本迁移的总体变化进一步归因到 PCP，在镜像支持的前提下补同版本控制组，并把该结果与跨版本 A/B 分开记录。

| 用例 | 指标 | A 实跑 | B 实跑 | 绝对差 | 变化百分比 |
|---|---|---:|---:|---:|---:|
| 64K＋1K，并发 8 | P 侧 Prefill 耗时或吞吐 | 待测 | 待测 | — | — |
| 64K＋1K，并发 8 | 平均 TTFT / P90 TTFT | 待测 | 待测 | — | — |
| 128K＋1K，并发 3 | P 侧 Prefill 耗时或吞吐 | 待测 | 待测 | — | — |
| 128K＋1K，并发 3 | 平均 TTFT / P90 TTFT | 待测 | 待测 | — | — |

异地回填时附两版镜像 digest、权重标识、P/D/代理实跑启动命令、启动日志、每轮 benchmark JSON 和 P 侧耗时或输入吞吐的采样口径。历史正式版一线原始脚本和日志如能补齐，另记录该原跑的实际参数，并注明它是否与复测矩阵一致。

## 在另一环境交给 Codex

在测试环境检出 `docs/glm53-mrv2-pcp8-retest` 分支，从仓库根目录打开新 Codex 会话，可直接发送下面这段任务说明。

> 先读 `docs/model_runner_v2/glm53-mrv2-pcp8-retest.md`。接手 GLM‑5.3‑744B 在 A5 650E 双机 1P1D 的性能复测。先核实此处两台机器各有 8 张可用 NPU、两个镜像和同一份权重。按文档对比 0.30.0 MRV1 TP8 + DSA‑CP 与 0.32.0 MRV2 TP1 × PCP8。优先跑 64K+1K（并发 8、32 请求）和 128K+1K（并发 3、12 请求），记录 P 侧 Prefill、端到端 TTFT 和实际启动参数。能跑时保存逐轮原始数据并计算变化百分比，缺条件时写明具体缺项。文档里的历史基线和 RC1 示例保留原有标注。
