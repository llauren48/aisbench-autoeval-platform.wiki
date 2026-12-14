<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--.font0
	{color:#000000;
	font-size:11.0pt;
	font-family:宋体;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:middle;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
-->
</style>
</head>
<body>
<!--StartFragment-->

序号 | 分组 | 字段名 | 中文含义 | 指标类型 | 统计粒度 | 有数据评测集数 | 评测集总数 | 面板位置 | 备注 |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | 运行状态 | 抓取进度 | 抓取阶段进度 | 进度 | 阶段 |   | 25 | R1C1 | 复合列：抓取进度\|评估进度 |  
2 | 运行状态 | 评估进度 | 评估阶段进度 | 进度 | 阶段 |   | 25 | R1C1 | 同上复合列 |  
3 | 运行状态 | 抓取 | 抓取结果状态 | 状态 | 结果 |   | 25 | R1C2 | 复合列：抓取\|评估\|整体失败率\|超时率 |  
4 | 运行状态 | 评估 | 评估结果状态 | 状态 | 结果 |   | 25 | R1C2 | 同上复合列 |  
5 | 精度 | acc | 准确率 | 比率 | 全局 | 12 | 25 | R1C3 |   |  
6 | 精度 | bon_acc | Best-of-N 准确率 | 比率 | 全局 | 12 | 25 | R7C2 |   |  
7 | 精度 | avg_score | 平均得分 | 均值 | 全局 | 3 | 25 | R2C1 | 覆盖极低 |  
8 | 质量 | 整体失败率 | 整体失败率 | 比率 | 全局 |   | 25 | R1C2 | 复合列 |  
9 | 质量 | 超时率 | 超时率 | 比率 | 全局 |   | 25 | R1C2 | 复合列 |  
10 | 质量 | error_rate | 错误率 | 比率 | 全局 | 12 | 25 | R7C3 |   |  
11 | 质量 | truncation_rate | 截断率 | 比率 | case | 12 | 25 | R3C1 | 粒度待确认 |  
12 | 质量 | avg_truncation_rate | 平均截断率 | 比率 | 全局 | 3 | 25 | R7C1 | 与 truncation_rate 疑似重复 |  
13 | Token | avg_prompt_token | 平均 prompt token | 均值 | 全局 | 15 | 25 | R2C3 |   |  
14 | Token | avg_completion_token | 平均 completion token | 均值 | 全局 | 15 | 25 | R2C2 |   |  
15 | Token | avg_think_token | 平均思考 token | 均值 | 全局 | 12 | 25 | R6C2 | 与 reasoning_tokens 疑似重复 |  
16 | Token | avg_total_tokens_per_case | 单 case 总 token 均值 | 均值 | case | 12 | 25 | R6C3 |   |  
17 | Token | avg_content_tokens_per_iter | 单轮内容 token 均值 | 均值 | iter | 12 | 25 | R4C3 |   |  
18 | Token | avg_completion_tokens_per_iter | 单轮 completion token 均值 | 均值 | iter | 12 | 25 | R4C2 |   |  
19 | Token | avg_completion_tokens_per_case | 单 case completion token 均值 | 均值 | case | 12 | 25 | R4C1 | 名称截断推断 |  
20 | Token | avg_reasoning_tokens_per_iter | 单轮推理 token 均值 | 均值 | iter | 12 | 25 | R6C1 |   |  
21 | Token | avg_reasoning_tokens_per_case | 单 case 推理 token 均值 | 均值 | case | 12 | 25 | R5C3 |   |  
22 | Token | avg_first_turn_prompt_tokens_per_case | 首轮 prompt token 均值 | 均值 | case | 12 | 25 | R5C1 | 名称截断推断 |  
23 | 时延 | avg_infer_time_per_sec | 平均推理耗时 | 均值 | sec | 11 | 25 | R3C2 |   |  
24 | 时延 | avg_judge_time_per_sec | 平均判分耗时 | 均值 | sec | 11 | 25 | R3C3 |   |  
25 | 迭代 | avg_iters_per_case | 平均迭代轮次 | 均值 | case | 3 | 25 | R5C2 |   |  
26 | 迭代 | max_iters_per_case | 最大迭代轮次 | 极值 | case | 3 | 25 | R8C2 |   |  
27 | 迭代 | min_iters_per_case | 最小迭代轮次 | 极值 | case | 3 | 25 | R8C3 |   |  
28 | 成本 | main_model_cost | 主模型成本 | 累加值 | 全局 | 12 | 25 | R8C1 |   |  
29 | NEXUS | nexus_finished_rate | 正常结束率 | 比率 | case | 25 | 25 | R10C1 |   |  
30 | NEXUS | nexus_null_rate | 空输出率 | 比率 | case | 25 | 25 | R11C1 |   |  
31 | NEXUS | nexus_environment_error_rate | 环境错误率 | 比率 | case | 25 | 25 | R9C2 |   |  
32 | NEXUS | nexus_inference_error_rate | 推理错误率 | 比率 | case | 25 | 25 | R10C2 |   |  
33 | NEXUS | nexus_toolcall_error_rate | 工具调用错误率 | 比率 | toolcall | 25 | 25 | R12C2 |   |  
34 | NEXUS | nexus_unknown_rate | 未知错误率 | 比率 | case | 25 | 25 | R12C3 |   |  
35 | NEXUS | nexus_max_iterations_rate | 迭代超限率 | 比率 | case | 25 | 25 | R10C3 |   |  
36 | NEXUS | nexus_context_length_exceed_rate | 上下文长度超限率 | 比率 | case | 25 | 25 | R9C1 | 名称截断推断 |  
37 | NEXUS | nexus_output_length_exceeded_rate | 输出长度超限率 | 比率 | case | 25 | 25 | R11C2 | 名称截断推断 |  
38 | NEXUS | nexus_runtime_error_by_agent | 按 agent 归因运行时错误 | 分组比率 | agent | 25 | 25 | R11C3 | 名称截断推断 |  
39 | NEXUS | nexus_runtime_error_by_env | 按环境归因运行时错误 | 分组比率 | env | 25 | 25 | R12C1 | 名称截断推断 |  
40 | NEXUS | nexus_exit_status | NEXUS 退出状态 | 状态 | case | 13 | 25 | R9C3 |   |  


<!--EndFragment-->
</body>

</html>
