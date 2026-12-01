# 实体关系三元组抽取 Skill（kg-triple-extraction）

从给定文本中抽取实体与关系，输出三元组（头实体、关系、尾实体）。关系限定为 使用、属于、验证、对比 四类，每条三元组附原文句子作为证据。

## 目录

```
SKILL.md                         Skill 本体（规则、工作流、自检、异常处理）
templates/triple-schema.json     result.json 字段字典、四类关系语义与示例
README.md                        本文档
```

## 四个硬性目标

1. 抽得准：头尾实体都是原文真实出现的对象。
2. 连得对：关系类型与方向与原文一致，只取 使用、属于、验证、对比 四类。
3. 有据可查：每条三元组绑定原文句子证据，可定位。
4. 全而不滥：覆盖有直接证据的三元组，不把共现、转述、推测当关系。

## 使用流程

1. 读 /input/case.json、/input/task.md 与材料文本。
2. 识别候选实体（记录 mention 与位置）。
3. 抽取三元组（只允许四类关系，方向按原文语义）。
4. 每条三元组绑定原文句子证据。
5. 实体别名合并、同名异指分开、三元组去重。
6. 自检后写 /app/output/result.json。

## 输出约定

result.json 必含 case_id、status、output_contract、triples、entities、uncertainty、change_log。triples 每条含 id、head、relation、tail、head_mention、tail_mention、direction、evidence、sentence_id。

## 限制

- 关系只允许 使用、属于、验证、对比 四类，不引入其他关系。
- 证据必须是原文句子原样引用，不改写、不推断。
- 只建原文明确表达的关系，共现与推测不建边。
- 正式案例由平台提供，本仓库不预置任何正式案例答案。
