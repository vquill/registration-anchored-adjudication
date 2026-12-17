# 登记锚定的碳排放因子争议裁决方法

[主合约](p2u/FinalRevised.sol)依据链上登记的数值树根和权威因子表哈希裁决来源争议。批量裁决时，合约核对一次因子表哈希，再逐条验证默克尔包含性证明。

在第 4.5 节的批量裁决实验中，省去逐条验签后，每条记录的平均开销从 20 872 Gas 降至 15 548 Gas，降低 25.5%。两组使用同一批 38 条记录，均判定 10 条违约。详见[实验汇总](p2u/revised_summary.json)中的 `batchSig`。

## 复现实验

在仓库根目录执行以下命令，用已有结果生成 `p2u/revised_summary.json`。

```sh
node p2u/run_revised.js --summary-only
```

重跑主实验时，先安装依赖，再执行汇总脚本。

```sh
npm ci
node p2u/run_revised.js
```

`run_revised.js` 运行下表中的六项实验和 FairDT 批量验证，读取 FairDT 单次验证、文献 [13] 和零知识对照的已有结果。单独重测对照方案后，再运行 `node p2u/run_revised.js --summary-only` 更新汇总。

实验采用 Node.js 22、Solidity 0.8.26 和 Ganache 7.9.2。编译目标为 EVM Paris，优化器运行次数设为 200。`env.js` 在本地启动测试链。

## 论文与实验文件

脚本和结果文件均位于 `p2u/`。单项实验可按 `node p2u/revised_scale_test.js` 的方式运行。

| 论文位置 | 实验 | 脚本 | 结果文件 |
|---|---|---|---|
| 表 1、图 3、表 6 | 规模开销与机制消融 | `revised_scale_test.js` | [revised_scale_result.json](p2u/revised_scale_result.json) |
| 表 2、表 4 | 攻击阻断、来源裁决与状态变更 | `revised_fix_test.js` | [revised_result.json](p2u/revised_result.json) |
| 表 3、图 4 | 公开核查案例与批量裁决 | `revised_batch_realcase_test.js` | [revised_batch_realcase_result.json](p2u/revised_batch_realcase_result.json) |
| 第 4.5 节 | 逐条验签对照 | `revised_batchsig_test.js` | [revised_batchsig_result.json](p2u/revised_batchsig_result.json) |
| 第 4.5、4.6 节 | 按裁决结果统计单次开销 | `revised_outcome_test.js` | [revised_outcome_result.json](p2u/revised_outcome_result.json) |
| 定理 2 | 位置、路径与回执绑定消融 | `revised_bind_test.js` | [revised_bind_result.json](p2u/revised_bind_result.json) |

## 对照实验

| 论文位置 | 实验 | 运行命令 | 结果文件 |
|---|---|---|---|
| 图 5 | FairDT 单次验证 | `node p2u/fairdt_test.js` | [fairdt_result.json](p2u/fairdt_result.json) |
| 图 5 | FairDT 批量验证 | `node p2u/fairdt_batched_test.js` | [fairdt_batched_result.json](p2u/fairdt_batched_result.json) |
| 图 5 | 文献 [13] 的仲裁流程 | `node p2u/chen_test.js` | [chen_result.json](p2u/chen_result.json) |
| 图 5 | Groth16 零知识对照 | `node p2u/zk_test.js` | [zk_result.json](p2u/zk_result.json) |
| 第 4.6 节 | FairDT 计价对照 | `node p2u/fairdt_sensitivity.js merge`<br>`node p2u/fairdt_sensitivity.js istanbul` | [fairdt_merge.json](p2u/fairdt_merge.json)<br>[fairdt_istanbul.json](p2u/fairdt_istanbul.json) |
| 第 4.6 节 | 文献 [13] 的伊斯坦布尔计价 | `HF=istanbul node p2u/chen_hardfork_test.js`（Bash） | [chen_istanbul.json](p2u/chen_istanbul.json) |

FairDT 计价对照在两种规则下使用同一批固定样本，取 20 次卖方作弊时 `complain` 交易的平均 Gas 开销。

[零知识电路](zk/ref.circom)使用 Circom 2.1.9 编译，共 4 693 个约束、6 个公开输入。编译命令见[编译记录](zk/compile_log.txt)。运行 `node p2u/zk_info.js` 可查看[约束文件](zk/ref.r1cs)与[证明密钥](zk/ref.zkey)的规模。`zk_test.js` 中的 10 条错误引用会触发 `Error in template RefConsistency`，对应证明生成失败的测试用例。

## 结果说明

- `Ruling` 事件的结果码依次为 0 不予受理、1 核算主体违约、2 质疑不成立、3 升级第三方、4 待复核。
- 图 5 和表 6 中，本文的单次来源裁决开销取 38 次争议的平均值，其中 10 次判核算主体违约，28 次判质疑不成立。汇总文件的 `compare.reduction` 按这两类结果分别计算降幅。
- 本文方案和直接存储方案在判核算主体违约时退还质疑方押金，并从核算主体保证金中划付 0.01 ETH。基线方案将押金退给胜诉方。全量重算统计重算树根的交易开销，零知识对照沿用原实验的 `resolve` 交易开销。FairDT 按投诉结果结算押金。文献 [13] 的开销取链上仲裁与链下仲裁记录两项之和。
- 实验以单一账户代表登记方，Gas 统计不含多签钱包的执行费用。随机签名和盐会改变交易数据中的零字节数量，重测时 Gas 可能略有变化。
