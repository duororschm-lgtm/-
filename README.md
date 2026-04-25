010序列检测器设计核心部分 (报告抄写内容)

根据《数字逻辑课程设计》要求，以下是必须写入报告“第三部分”的4项核心内容的纯 Markdown 格式整理，您可以直接将其复制到支持 Markdown 的编辑器（如 Typora, Obsidian 等）或直接作为参考录入 Word 文档中。

1. 状态定义与转移图

本设计采用 Moore 型有限状态机。为检测允许重叠的 010 序列，定义 4 个状态：

S0 (00)：初始状态，未收到有效序列。

S1 (01)：已接收到有效序列 0。

S2 (10)：已接收到有效序列 01。

S3 (11)：已接收到完整序列 010，此时输出为 1。

状态转移图：

stateDiagram-v2
    direction LR
    S0: S0 (00) / Z=0
    S1: S1 (01) / Z=0
    S2: S2 (10) / Z=0
    S3: S3 (11) / Z=1

    S0 --> S1 : X=0
    S0 --> S0 : X=1
    S1 --> S1 : X=0
    S1 --> S2 : X=1
    S2 --> S3 : X=0
    S2 --> S0 : X=1
    S3 --> S1 : X=0
    S3 --> S2 : X=1


2. 状态转换与输出真值表

设输入信号为 $X$，当前状态为 $Q_1 Q_0$，次态为 $Q_1^* Q_0^*$，输出为 $Z$。
结合 JK 触发器的激励表，得到完整的状态转换表：

现态 $Q_1 Q_0$

输入 $X$

次态 $Q_1^* Q_0^*$

输出 $Z$

$J_1$

$K_1$

$J_0$

$K_0$

0 0

0

0 1

0

0

d

1

d

0 0

1

0 0

0

0

d

0

d

0 1

0

0 1

0

0

d

d

0

0 1

1

1 0

0

1

d

d

1

1 0

0

1 1

0

d

0

1

d

1 0

1

0 0

0

d

1

0

d

1 1

0

0 1

1

d

1

d

0

1 1

1

1 0

1

d

0

d

1

(注：d 代表无关项 Don't care。因是 Moore 型，输出仅与当前状态相关，因此输出方程直接可得：$Z = Q_1 \cdot Q_0$)

3. 卡诺图与方程求解

根据状态转换表，绘制各个驱动端 ($J_1, K_1, J_0, K_0$) 的卡诺图并化简求得驱动方程：

$J_1$ 的卡诺图

$Q_1$ \ $Q_0 X$

00

01

11

10

0

0

0

1

0

1

d

d

d

d

化简得：$J_1 = Q_0 \cdot X$

$K_1$ 的卡诺图

$Q_1$ \ $Q_0 X$

00

01

11

10

0

d

d

d

d

1

0

1

0

1

化简得：$K_1 = \overline{Q_0}X + Q_0\overline{X} = Q_0 \oplus X$

$J_0$ 的卡诺图

$Q_1$ \ $Q_0 X$

00

01

11

10

0

1

0

d

d

1

1

0

d

d

化简得：$J_0 = \overline{X}$

$K_0$ 的卡诺图

$Q_1$ \ $Q_0 X$

00

01

11

10

0

d

d

1

0

1

d

d

1

0

化简得：$K_0 = X$

4. 逻辑电路图 (直角规范版)

根据上述驱动方程与输出方程，得到硬件逻辑连线图。画图时请使用标准逻辑门符号（1个非门，2个与门，1个异或门）连接到 JK 触发器。

%%{init: {"flowchart": {"curve": "step", "rankSpacing": 40, "nodeSpacing": 40}}}%%
flowchart LR
    X([输入 X])
    CLK([时钟 CLK])

    subgraph LogicGates [组合逻辑门电路]
        direction TB
        NOT1[NOT 非门]
        AND1[AND 与门]
        XOR1[XOR 异或门]
    end

    subgraph FF0 [FF0: 低位 JK触发器]
        direction TB
        J0[J0 端口]
        K0[K0 端口]
        Q0((Q0 输出))
    end

    subgraph FF1 [FF1: 高位 JK触发器]
        direction TB
        J1[J1 端口]
        K1[K1 端口]
        Q1((Q1 输出))
    end

    AND2[AND 与门]
    Z([输出 Z])

    %% 输入 X 的分配
    X ---> NOT1
    NOT1 ---> J0
    X ---> K0
    
    X ---> AND1
    X ---> XOR1

    %% Q0 的反馈连接
    Q0 --->|反馈| AND1
    AND1 ---> J1
    
    Q0 --->|反馈| XOR1
    XOR1 ---> K1

    %% 输出计算逻辑
    Q1 ---> AND2
    Q0 ---> AND2
    AND2 ---> Z

    %% 时钟线
    CLK -.-> FF0
    CLK -.-> FF1
