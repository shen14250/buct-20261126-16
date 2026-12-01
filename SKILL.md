---
name: kg-triple-extraction
description: "Extract entity relation triples from a given text with relations limited to use belong verify compare and attach the original sentence as evidence for each triple."
---

# 实体关系三元组抽取 Skill

从给定文本中抽取实体与关系，输出三元组（头实体、关系、尾实体）。关系限定为 使用、属于、验证、对比 四类，每条三元组附原文句子作为证据。本 Skill 只规定规则与方法，抽取与判断由模型完成。

## 四个硬性目标

1. 抽得准：头实体与尾实体都是文本中真实出现的对象，是原文用词，不是模型凭常识补全的概念，也不是未消解指代的代词。
2. 连得对：关系类型与方向（头到尾）与原文语义一致，关系只取 使用、属于、验证、对比 四类，不引入其他关系。
3. 有据可查：每条三元组都绑定原文句子作为证据，证据原样引用，能定位到具体句子。
4. 全而不滥：覆盖文本中所有有直接证据的三元组，但共现、顺带提及、转述、推测、计划不构成关系，不建三元组。

## 执行步骤

### 第 1 步 读输入与材料边界

1. 读 /input/case.json，取 case_id、任务要求、output_contract、材料文件路径。
2. 读 /input/task.md 与材料文本（material.json 或 primary/secondary-material.json）。
3. 以实际文本内容为准，不凭文件名或标签猜测。文本缺失或无法解析时标 status=failed 并说明原因。

### 第 2 步 识别候选实体

1. 从文本中逐句找出真实出现的实体提及（mention），保留原文原始表述。
2. 每个实体记录：唯一 id、原始表述、出现位置（sentence_id 或 paragraph_id）、辅助类型（对象、方法、工具、材料、结论、指标等，仅作辅助不强制）。
3. 代词需消解到先行词后才可作为实体；指代不明的不建实体。

### 第 3 步 抽取三元组（连得对）

1. 在实体对之间，仅当原文明确表达某种关系时才建三元组。
2. 关系只允许四类，按原文语义归类：
   1. 使用：头实体使用、采用、应用、基于尾实体（方法、工具、材料、设备、试剂）。
   2. 属于：头实体属于、是、构成尾实体（类别、从属、组成关系）。
   3. 验证：头实体验证、证明、支持、证实、否定、推翻尾实体（结论、假设、模型）。
   4. 对比：头实体与尾实体进行比较、对比、优于、低于（性能、结果、指标）。
3. 方向按原文语义确定头到尾，同一事件不重复建反向边，除非原文确实存在两个方向。
4. 共现、顺带提及、综述转述、推测、计划、愿望不建关系。

### 第 4 步 绑定证据（有据可查）

1. 每条三元组绑定一条原文句子作为证据，原样引用，不改写。
2. 记录证据句位置（sentence_id），以及头实体、尾实体在句中的原始表述（head_mention、tail_mention）。
3. 一条句子支持多条三元组时可共用证据，但每条三元组都必须各自绑定证据。

### 第 5 步 实体对齐与去重

1. 同一实体的别名、缩写、大小写、全称与简称合并为一个实体 id，保留全部 mention。
2. 不同对象即使同名也不合并，各自独立 id。
3. 完全相同的三元组去重，只保留证据最完整的一条。

### 第 6 步 自检

1. 逐条核对关系是否属于 使用、属于、验证、对比 四类之一。
2. 逐条核对三元组方向是否与证据句语义一致。
3. 逐条核对是否绑定原文句子、能否定位。
4. 核对头尾实体是否真实出现在文本中。
5. 核对是否有遗漏的、有直接证据的三元组未抽取。

### 第 7 步 导出

1. 写 /app/output/result.json，必须是合法 JSON。
2. 必含字段见下方 output_contract。
3. 不写二进制文件、不写 .py 脚本、不产生 __pycache__ 目录。

## 输出约定（output_contract）

result.json 顶层字段如下：

1. case_id：来自输入 case.json 的 case_id，原样回填。
2. status：success、partial 或 failed。
3. output_contract：对象，逐项声明本任务要求的输出字段及含义。
4. triples：数组，每条三元组一个对象，字段为：
   1. id：三元组唯一编号，如 T001。
   2. head：头实体 id。
   3. relation：四类之一，取值 使用、属于、验证、对比。
   4. tail：尾实体 id。
   5. head_mention：头实体在证据句中的原始表述。
   6. tail_mention：尾实体在证据句中的原始表述。
   7. direction：头到尾的方向说明。
   8. evidence：原文句子原样引用。
   9. sentence_id：证据句位置。
5. entities：数组，每个实体一个对象，字段为 id、mentions（全部原始表述数组）、first_sentence_id。
6. uncertainty：数组，记录关系方向或指代存在歧义、无法确定是否建边的条目及原因。
7. change_log：数组，记录本次处理的关键取舍，如合并了哪些别名、去重了哪些三元组。

## 自检清单

1. 三元组是否只使用 使用、属于、验证、对比 四类关系。
2. 每条三元组是否都绑定原文句子证据。
3. 头尾实体是否都真实出现在文本中。
4. 实体别名是否已合并、同名异指是否已分开。
5. result.json 是否合法 JSON 且含 case_id、status、output_contract、triples、entities、uncertainty、change_log 全部字段。

## 异常处理

1. 文本缺失或无法解析：标 status=failed，triples 与 entities 置空，说明原因。
2. 关系无法归入四类：不建三元组，在 uncertainty 记录原文与原因。
3. 关系方向有歧义：按最直接的字面语义取方向，并在 uncertainty 记录歧义。
4. 指代不明：不建实体，在 uncertainty 记录。
5. 无任何关系可抽取：status=success，triples 置空，uncertainty 说明文本内容。

## 资源

templates/triple-schema.json 给出四类关系的语义说明、result.json 的字段字典与示例。README.md 为使用说明。
