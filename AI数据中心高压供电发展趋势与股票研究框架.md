# AI 数据中心高压供电：从 54V 机架到 800VDC 电力骨干

> 资料截至 2026 年 6 月 29 日。本文用于产业与股票研究，重点区分已核实事实、基于事实的推理和仍待验证的变量，不构成投资建议。

## 一、先说结论

AI 数据中心采用更高电压供电，不是因为“800V”这个数字更先进，而是因为单机架功率正从数十千瓦走向数百千瓦，未来的旗舰系统甚至指向兆瓦级。功率一定时，电压越低，电流越大；电流过大不仅增加铜排、线缆和连接器体积，还会放大电阻损耗、占用机架空间，并使散热与维护变得困难。因此，**提高数据中心内部配电电压，是高密度 AI 计算继续扩展时具有较高确定性的工程方向。**

但这条确定趋势不能被简化成“英伟达采用 800V，所以所有 800V 功率芯片公司都会大涨”。截至目前，更准确的判断是：

1. **高压直流配电是确定方向，800VDC 是当前最有影响力的候选架构之一。** NVIDIA 计划从 2027 年的 Kyber／Rubin Ultra 体系开始支持 1MW 级机架；OCP 也已把高压直流作为开放行业议题，而非 NVIDIA 的封闭供应链。
2. **800V 还不是全球统一、完成定型的唯一标准。** 不同厂商仍在比较 800V、±400V、其他直流电压、侧边电源柜与集中式供电等路线，保护、连接、直流电弧和认证体系也仍在补课。
3. **2027 更可能是首批部署节点，不必然是全行业收入爆发或股价起点。** 股价通常提前交易预期；量产还要经过样机、客户验证、小批量部署、良率爬坡和标准认证。
4. **最大收入池未必等于最大利润池，最直接的芯片弹性也未必等于最佳股票。** 系统设备的单站价值大但业务纯度低；功率半导体更直接但供应商多、降价快；保护、连接和控制环节金额较小，却可能因认证与安全责任拥有更强黏性。
5. **真正需要研究的不是“谁在 NVIDIA 名单里”，而是谁能把技术资格变成可重复订单、合理利润和超出市场预期的盈利。**

## 二、为什么高压供电会成为必选项

### 1. 最底层的物理约束

电功率满足：

\[
P=V\times I
\]

导体上的电阻损耗近似为：

\[
P_{loss}=I^2R
\]

如果用最简化的直流模型计算，1MW 功率在 54V 下对应约 18,519A，在 800V 下对应约 1,250A，电流相差约 14.8 倍。实际系统还涉及三相交流、双极直流、冗余和转换效率，不能直接拿这两个数字设计设备，但方向不会改变：**同样的功率下，提高电压可以显著降低电流；而电阻损耗随电流平方变化。**

NVIDIA 给出的工程例子是，若 1MW 机架继续使用 54VDC 铜排，单机架可能需要约 200kg 铜；沿用现有电源架构还可能占用最多 64U 空间。其提出的 800VDC 方案把 AC/DC 转换移出计算机架，再把 800V 送到计算节点附近进行 DC/DC 降压。[NVIDIA：800VDC 架构](https://developer.nvidia.com/blog/nvidia-800-v-hvdc-architecture-will-power-the-next-generation-of-ai-factories/)

所以，架构改变的第一原因不是节省几个百分点电费，而是**低压大电流方案开始碰到空间、铜量、热和可维护性的共同边界**。

### 2. AI 负载与传统服务器不同

AI 加速器不仅平均功率高，负载还会快速波动。大规模训练和推理可能令整组 GPU 同时升降功率，电网和传统 UPS 却偏好平稳负载。单纯把电压提高，并不能解决这种波动，因此 NVIDIA 的完整设想是“800VDC 配电 + 多时间尺度储能”：

- 毫秒至秒：靠近机架的电容或超级电容吸收尖峰；
- 秒至分钟：BBU 或设施级电池处理较慢的负载变化和短时穿越；
- 更长时间：UPS、发电机、微电网和电网侧储能维持韧性。

这意味着高压供电并不是一颗芯片的替换，而是**配电、功率变换、保护、储能、热管理和控制软件的系统重构**。[NVIDIA：800VDC 生态与多时间尺度储能](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/)

## 三、从电网到 GPU：价值量究竟搬到哪里

传统高密度 AI 机架大致经历：

**中压交流 → 低压交流 → UPS／PDU → 机架 PSU → 48/54V 母线 → 12V／更低电压 → GPU 核心电压。**

800VDC 的目标形态则是：

**中压交流 → 集中式整流器或固态变压器 → 800VDC 母线 → 直流保护与配电 → 800V 转 50V／12V／6V → 核心供电模块 → GPU。**

NVIDIA 的 Kyber 参考路径采用靠近 GPU 的高变比 64:1 LLC 转换器，将 800V 降到 12V；但 ST 等厂商同时在开发 800V 直转 50V、12V 和 6V 的多种方案，说明中间母线尚未完全锁定。[NVIDIA：Kyber 的 64:1 转换](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [ST：800V 转 50V／12V／6V 产品组合](https://newsroom.st.com/zh/media-center/press-item.html/t4766.html)

| 环节 | 架构变化 | 可能的价值迁移 | 主要壁垒 | 主要风险 |
|---|---|---|---|---|
| 中压输入与 AC/DC | 从多级转换走向集中整流，远期可能由 SST 直接中压转 800VDC | 整流模块、SiC 模块、磁性器件、控制、变压与开关设备 | 高压安全、效率、冗余、设施认证与服务网络 | 集中式路线可能晚于侧边电源柜；项目周期长 |
| Power rack／sidecar | PSU 从计算机架移到相邻电源柜 | 三相 PSU、BBU、功率柜、液冷与系统集成 | 客户联合设计、瞬态响应、热管理、可靠性 | 系统收入大但毛利未必高；可能被设施级供电替代 |
| 800VDC 配电 | 形成新的直流母线 | 母线、连接器、熔断器、断路器、固态保护、计量 | 直流灭弧、热插拔、故障隔离与认证 | 标准仍在形成；单件价值不一定大 |
| 800V→50/12/6V | 机架内新增高变比、高频 DC/DC | 650/700V GaN、1200V SiC、低压 GaN、驱动和磁性器件 | 高频效率、封装散热、磁集成、良率 | 路线未定，GaN／SiC／Si 边界可能变化 |
| 低压母线→核心电压 | 电流升至数千安，供电更靠近芯片，可能走垂直供电 | VRM、DrGaN、控制器、低压 MOS、封装基板 | 快速瞬态、低寄生参数、与 GPU 封装协同 | 并非 800V 专属；GPU 厂商和封装厂可能内化价值 |
| 储能与控制 | 从备用电源扩展为主动平滑 GPU 负载 | BBU、超级电容、PCS、EMS、微电网软件 | 寿命、安全、控制算法与系统责任 | 电芯易商品化；价值量取决于备电时长，不能只按 MW 比较 |

这张表揭示一个容易忽略的事实：**800V 不是简单增加一层器件，而是减少一部分旧的 AC/DC 与 PSU，同时在别处增加高压 DC/DC、保护和储能。** 研究“增量价值量”时，必须用新增价值减去被替代价值，不能把新架构中的全部器件都算作增量。

## 四、SiC、GaN 与硅：不是三选一

### 1. SiC：更适合高压、大功率和设施侧

SiC 的高耐压、高温与低损耗特性，使其更适合 1200V、1700V 乃至更高电压等级的整流器、三相 AC/DC、SST 和高功率模块。ROHM 的 800V 方案把 1200V SiC 作为 power rack 和部分 800V→50V 级转换的重要器件；OCP 也把 SiC 视为中压 SST 的关键宽禁带材料之一。[ROHM：800VDC AI 服务器白皮书](https://fscdn.rohm.com/en/products/databook/white_paper/common/800vdc_architecture_solution_for_ai_server_wp-e.pdf) [OCP：数据中心直流配电白皮书](https://www.opencompute.org/documents/dcf-power-distribution-lvdc-white-paper-version-1-0-final-pdf-1)

### 2. GaN：更适合高频、高功率密度和靠近负载

GaN 的开关速度和低寄生特性，有利于提高频率、缩小磁性器件和电容。在 650/700V 等电压段，它可用于 800V 降压的高频转换；在 100V、40V、15V 等低压段，又可覆盖 48V→12V、12/6V→核心电压和未来垂直供电。ST 已展示 12kW、800V 输入、1MHz、效率超过 98% 的 GaN LLC 原型；英诺赛科也展示了 12kW、800V→48V 的全 GaN 方案，但这些技术样机仍不能自动等同于量产份额。[ST：12kW GaN 原型](https://newsroom.st.com/media-center/press-item.html/t4727.html) [英诺赛科：800V 到 GPU 的全 GaN 路径](https://www.innoscience.com/cn/news/press-releases/11227)

### 3. 硅：不会消失

硅 MOSFET、控制器、驱动器、eFuse、热插拔、监控芯片和低成本辅助电源仍会存在。在频率、体积或效率没有逼近极限的环节，成熟硅工艺的成本与供应链优势依旧强。更现实的结构是：

**设施高压侧以 SiC 为主，高频高密度 DC/DC 中 GaN 渗透加快，控制与部分低压功率仍由硅承担。**

这个边界不是定律。封装、拓扑、磁性器件、冷却和成本进步，都可能改变材料选择；而器件厂发布的白皮书天然会强调自己拥有的材料组合，因此应把实验效率视为工程证据，把“某材料必然统治全链路”视为待验证的商业主张。

## 五、800V 会不会成为行业标准，而不仅是“达链”

答案是：**不应局限在 NVIDIA 供应链，但也不能把它写成已经统一的行业标准。**

支持“行业化”的证据有三层：

1. NVIDIA 公布的生态覆盖模拟与功率芯片、电源模块、系统设备等多个环节，并同时列出 Analog Devices、Infineon、Innoscience、MPS、Navitas、onsemi、Renesas、ROHM、ST、TI、Delta、Lite-On、Eaton、Schneider、Vertiv 等多家企业。进入名单代表共同开发或生态参与，不代表独家供货或确定订单。[NVIDIA 生态名单](https://developer.nvidia.com/blog/nvidia-800-v-hvdc-architecture-will-power-the-next-generation-of-ai-factories/)
2. 2026 年 3 月发布的 OCP 直流配电白皮书，参与者来自 AWS、Google、Microsoft、AMD、NVIDIA、ABB、Eaton、Schneider、Vertiv、Siemens、UL 等多类机构。这说明高压直流已经超出单一 GPU 厂商的产品定义，进入数据中心运营商、设备商和标准机构共同讨论的阶段。[OCP 直流配电白皮书](https://www.opencompute.org/documents/dcf-power-distribution-lvdc-white-paper-version-1-0-final-pdf-1)
3. 电动车、光伏和工业直流系统已经积累了 800V 及更高电压器件、连接和安全经验，可以为数据中心迁移提供起点。

但 OCP 白皮书明确表示，其目的不是推广单一解决方案；截至 2026 年，系统拓扑、直流电弧、故障行为、连接器和全球认证仍有缺口，许多产品尚未针对数据中心 800V／1500VDC 完成验证。换言之，**800VDC 已经是强势架构方向，但“标准形成”与“规模出货”仍是未来两道门槛。**

## 六、2026—2030 年可能怎样演进

### 阶段一：2026，样机、参考设计和客户验证

这一阶段最容易被资本市场误读。厂商集中展示 800V power rack、功率板和 SST，但“发布”“展示”“加入生态”与“量产订单”并不是同一证据等级。LITEON 表示其 50VDC power rack 已量产，而 800VDC power rack 计划在 2026 年下半年进入验证；Vertiv 的公开表述也是 800V 产品组合计划于 2026 年下半年推出，以配合 2027 年平台。[LITEON 2026 年一季度业绩说明](https://www.liteon.com/en/news/press-center/content/quarterly-first-eps-2026) [Vertiv：800V 工程就绪与产品计划](https://investors.vertiv.com/news/news-details/2025/From-Vision-to-Readiness-Vertiv-Collaborates-with-NVIDIA-to-Advance-800-VDC-Platform-Designs-to-Power-the-Next-Generation-of-AI-Factories/default.aspx)

### 阶段二：2027，首批高密度平台导入

NVIDIA 明确把 800VDC 与 Kyber／Rubin Ultra 及 1MW 级机架联系起来，时间起点为 2027。需要特别避免一个词义陷阱：**“Rubin 采用 800V”说得过宽。** Vera Rubin NVL72 计划在 2026 年下半年出货；800V 对应的是之后的 Kyber／Rubin Ultra 路线，而不是所有名为 Rubin 的产品。[NVIDIA：Vera Rubin 与 Kyber 产品节奏](https://developer.nvidia.com/blog/nvidia-vera-rubin-pod-seven-chips-five-rack-scale-systems-one-ai-supercomputer/)

2027 年最值得确认的不是新闻发布数量，而是：客户验证是否完成、首批部署多少 MW、单 MW 器件价值量多少、供应商份额多少、毛利率是否高于旧产品。

### 阶段三：2028—2029，架构复制与标准补齐

如果首批部署证明可靠，sidecar 方案可能从旗舰 GPU 机架复制到更多高密度集群，保护、连接、母线和冷却规格逐渐标准化。这个阶段才更接近“产业放量”，但其速度取决于 AI 资本开支、电力接入、数据中心建设周期和客户对新架构的风险容忍度。

### 阶段四：2029 年以后，设施级 DC 与微电网

远期形态可能从每个计算机架旁放置 power rack，转向数据厅或设施级集中 AC/DC，甚至用 SST 将中压交流直接转换为 800VDC，并与储能、光伏、燃料电池或其他本地电源形成直流微电网。Eaton 已推出可直接将中压交流转为低压 AC 或 DC 的固态变压器方案，标称 800VDC 转换效率超过 97%；但 SST 的经济性、可靠性和认证仍要由真实项目检验。[Eaton：中压固态变压器](https://www.eaton.com/us/en-us/catalog/medium-voltage-power-distribution-control-systems/medium-voltage-solid-state-transformer.html)

以上时间表中，2026 的验证和 NVIDIA 2027 的平台规划属于公开事实；2028 年之后的渗透速度属于情景推演，不应当作确定订单。

## 七、每 MW 价值量：为什么不能只看“芯片更多了”

Infineon 在 2026 年投资者材料中给出的公司口径是：当前约 125kW AI 机架的 Infineon 器件含量约 1.5 万美元；未来超过 1MW 的架构中，公司含量超过 10 万美元。换算后，二者都大致处于每 MW 十万美元量级，而不是随机架功率增长而成倍提高。[Infineon 2026 财年一季度投资者材料，第 55—58 页](https://www.infineon.com/assets/row/public/documents/corporate/investors/presentations/2026/2026-02-04-q1-fy26-investor-presentation-v01-00-en.pdf)

这个数据不能代表全行业，也包含公司希望展示增长机会的立场，但它提供了重要反证：

> **800V 最大的确定增量，可能首先来自 AI 数据中心总 MW 的扩大和器件组合迁移，而不一定来自每 MW 功率半导体价值量暴增。**

用于公司建模时，可以采用以下拆解：

\[
800V相关收入 = 新增部署MW \times 单MW器件价值 \times 公司份额
\]

\[
增量营业利润 = 800V相关收入 \times 营业利润率 - 新增研发、验证与资本开支
\]

股票回报还要再增加一层：

\[
股价变化 \approx 盈利预期变化 + 估值倍数变化
\]

因此，即使行业收入上升，只要出货低于市场预期、降价快于成本下降、份额不及预期，或估值已经提前透支，股价仍可能下跌。

## 八、公开商业证据：谁已经越过哪一道门

下表只描述截至 2026 年 6 月 29 日可核验的公开证据，不作买入排序。

| 公司／类别 | 已公开证据 | 证据所处阶段 | 不能由此推出什么 |
|---|---|---|---|
| LITEON／电源系统 | 50V power rack 已量产；800V power rack 计划 2026H2 验证；2026 年 AI 相关产品预计约占收入 30% | 现有 AI 电源已放量，800V 待验证 | 不能把现有 AI 收入全部算成 800V |
| Delta／电源与冷却 | 展示 660kW 800V power rack、480kW BBU，宣称 AC/DC 效率最高 98% | 系统样机／展示 | 没有公开证明同规模量产订单 |
| Vertiv／基础设施 | 800V 产品组合计划 2026H2 推出 | 工程就绪／产品化前夕 | 不代表已确认的 2027 收入规模 |
| Eaton／电气系统 | 发布 800V 参考架构，覆盖超级电容、母线、连接器，并推出 MVSST | 参考设计与设施级产品 | 800V 只占其庞大业务的一部分，纯度较低 |
| Schneider／电气系统 | 覆盖转换、保护、计量与 sidecar；认为近期以机架旁 power rack 最可行 | 方案设计与系统集成 | 不能据此推断独家份额 |
| ST／功率半导体 | 完成 12kW GaN 原型全功率测试，推出 800V→50/12/6V 组合；公司预计 2026 年数据中心收入约 10 亿美元 | 芯片与原型验证，已有数据中心业务 | 数据中心收入包含光互连、控制和其他电源，并非全是 800V |
| onsemi／功率半导体 | 2026Q1 AI 数据中心收入同比超过翻倍，覆盖多个芯片厂与云厂商 | 现有 AI power tree 已有收入 | 未披露其中 800V 的收入和订单占比 |
| Navitas／GaN+SiC | 展示 800V→6V／50V 功率板和 250kW SST；2026Q1 总收入规模仍较小 | 高弹性技术期权 | 样机和目标市场不等于客户量产份额 |
| 英诺赛科／GaN | 2025 年 AI 与数据中心收入 6,319 万元，同比增长 50.2%，并披露多项 design-in | 已有小规模相关收入，800V 设计导入 | 该收入仅约占公司 2025 年总收入 5.2%，且不能全部视为 800V 量产 |

资料来源：[LITEON](https://www.liteon.com/en/news/press-center/content/quarterly-first-eps-2026)、[Delta](https://brandnews.deltaww.com/EN/IoTSolutionsDetail/12772)、[Vertiv](https://investors.vertiv.com/news/news-details/2025/From-Vision-to-Readiness-Vertiv-Collaborates-with-NVIDIA-to-Advance-800-VDC-Platform-Designs-to-Power-the-Next-Generation-of-AI-Factories/default.aspx)、[Eaton](https://www.eaton.com/ca/en-gb/company/news-insights/news-releases/2025/eaton-unveils-next-generation-architecture.html)、[Schneider](https://www.se.com/ww/en/insights/ai-and-technology/artificial-intelligence/vdc-powering-the-future-of-ai-data-centers/)、[ST](https://newsroom.st.com/media-center/press-item.html/c3396.html)、[onsemi](https://investor.onsemi.com/news-releases/news-release-details/onsemi-reports-first-quarter-2026-results)、[Navitas](https://ir.navitassemi.com/news-releases/news-release-details/navitas-semiconductor-announces-first-quarter-2026-financial)、[英诺赛科 2025 年报](https://www.hkexnews.hk/listedco/listconews/sehk/2026/0430/2026043003656.pdf)。

英诺赛科是一个很好的论证校准案例。它确实进入 NVIDIA 800V 生态，也确实已有 AI／数据中心收入；但 2025 年公司总收入为 12.13 亿元，毛利率 7.3%，全年亏损 8.41 亿元，经营现金净流出 8.06 亿元。由此可以推出“公司拥有高弹性的潜在增长入口”，却不能直接推出“800V 放量必然带来同幅度利润与股价上涨”。[英诺赛科 2025 年报](https://www.hkexnews.hk/listedco/listconews/sehk/2026/0430/2026043003656.pdf)

## 九、股票研究应该怎样收敛

### 1. 先按利润来源，而不是按概念标签分组

| 研究组 | 代表性观察对象 | 研究重点 |
|---|---|---|
| 电气系统与基础设施 | Eaton、Schneider、Vertiv、ABB | 订单、积压、服务能力、数据中心业务占比、800V 是否带来毛利提升 |
| power rack／PSU／BBU／液冷 | Delta、LITEON、Flex、麦格米特等 | 量产时间、客户验证、单 MW 售价、BBU 配置、系统毛利与客户集中度 |
| 功率半导体 | Infineon、ST、onsemi、ROHM、Navitas、英诺赛科等 | 各电压段设计导入、晶圆产能、封装良率、ASP、份额和材料路线 |
| 保护与互连 | 断路器、熔断器、母线、连接器、固态保护厂商 | 认证、直流灭弧、热插拔、故障隔离、是否形成小而强的高毛利环节 |
| 储能与微电网 | BBU、超级电容、PCS、EMS 与系统集成商 | 储能时长、循环寿命、软件控制、是否从备用电源变成主动功率调节 |

进入 NVIDIA 或 OCP 名单只能作为“技术资格初筛”，不能替代订单与财务验证。尤其对麦格米特等名单公司，应先找 800V 相关客户验证、量产时间和收入披露，再讨论估值。

### 2. 用五道门检查公司是否真正受益

1. **技术门：** 是否有对应电压、功率、效率和散热能力的可工作样机？
2. **认证门：** 是否通过目标客户验证、数据中心安全认证与系统联调？
3. **订单门：** 是否披露量产订单、出货量或至少明确 SOP 时间，而不仅是合作新闻？
4. **利润门：** 新产品能否提高毛利率和经营现金流，还是收入越大亏损越大？
5. **估值门：** 当前市值已经隐含多少 2027—2030 年收入、份额和利润率？

最有价值的研究对象，不一定是技术故事最纯的公司，而是**最早跨过前三道门、能够跨过利润门，同时估值还没有完全跨过第五道门的公司。**

### 3. 建立季度跟踪表

每个季度至少更新以下变量：

- NVIDIA、AMD 与主要云厂商的高密度机架路线和实际交付时间；
- 800V 客户验证、量产启动和部署 MW；
- 800V→50V、12V、6V 哪条中间母线路线获得更多订单；
- 单 MW 电源系统和功率半导体价值量；
- GaN、SiC、硅各自的 ASP、良率、产能利用率和份额；
- 直流断路器、连接器、母线和认证标准进度；
- AI 电源相关收入、毛利率、库存、应收账款与经营现金流；
- 公司估值相对于订单和盈利上修的变化。

## 十、当前仍应保留的未知

这些问题不是文章的漏洞，而是未来研究最有价值的变量：

1. 800VDC 会成为跨厂商统一接口，还是与 ±400V、其他电压和 AC 架构长期并存？
2. 近期 sidecar 与远期集中式 800V／SST 之间，价值量会怎样迁移？
3. 800V 最终会降到 50V、12V、6V，还是按系统类型分化？
4. GaN 与 SiC 在 800V 输入级的边界由效率、成本、可靠性还是供应能力决定？
5. 2027 首批 800V 机架实际交付多少，客户是否愿意承担新架构的认证和运维风险？
6. 每 MW 新增半导体价值到底有多少，其中多少只是替代旧 PSU 和硅器件？
7. NVIDIA 之外，AMD、自研 ASIC 和超大规模云厂商会采用兼容架构还是自定义方案？
8. 供应商的 design-in 能否变成可持续份额，还是二供／三供压价后趋于商品化？
9. 800V 节能、节铜和释放计算空间的收益，能否覆盖改造、保护、冷却和培训成本？
10. 当前股价已经折现了多少 2027—2030 年增长？

在本次查阅的一手公开资料中，尚未找到能够独立核对的、大规模 800V 数据中心量产订单金额、部署 MW 和供应商份额。因此，现阶段最合理的表述是：**产业方向已经成立，商业规模仍待证明。**

## 十一、值得保留的发散方向

### 1. 储能可能从配角变成核心部件

如果 GPU 负载波动成为电网接入约束，BBU、超级电容、PCS 和 EMS 的作用将从“停电时兜底”转向“日常平滑功率”。这可能创造比单纯功率芯片更大的系统收入，但电芯本身也可能迅速商品化，利润更可能留在控制、认证和集成环节。

### 2. SST 可能重写数据中心电气设备边界

固态变压器若能直接完成中压 AC→800VDC，同时集成隔离、保护、双向功率和储能接口，可能减少传统变压器、UPS、PDU 和整流器层级。它既是最大的远期新增半导体机会之一，也可能是标准、安全和可靠性风险最高的路线之一。

### 3. 直流保护可能是被忽视的小赛道

直流没有自然过零点，灭弧和故障隔离比交流困难。OCP 把 DC arc flash、系统级保护和连接器标准列为待解决问题。若某些厂商率先通过认证，可能形成“小市场、高责任、高黏性”的利润池；但市场容量需要单独核算，不能因为重要就假设收入巨大。

### 4. 供电与液冷会越来越难分开研究

高功率 power rack 自身也产生可观热量。早期 sidecar 可能使用风冷，随后可能并入液冷回路；设施级 800V 又会改变 CDU、冷机和辅助设备的供电方式。未来的胜出者可能不是单点效率最高的器件厂，而是能够共同设计电、热、机械与控制系统的供应商。[Schneider：800V 与冷却架构](https://blog.se.com/datacenter/2026/04/15/800-vdc-data-center-cooling-infrastructure-evolution-operational-impact/)

### 5. “节铜”不等于铜需求下降

800V 可以减少单位功率的铜用量，但 AI 数据中心总 MW 可能快速增加。最终铜需求取决于“单位 MW 铜强度下降”与“总建设规模上升”谁更快，不能只凭单机架节铜结论交易铜价。

## 十二、结语

AI 数据中心高压供电的真正逻辑不是“某个 GPU 使用 800V”，而是：

**算力密度上升 → 机架功率上升 → 低压大电流触及物理与空间边界 → 配电电压提高、转换位置重排 → 功率半导体、系统设备、保护、储能与冷却的价值重新分配。**

这条因果链的前半段已经得到物理约束、NVIDIA 路线和 OCP 行业协作的共同支持，确定性较高；后半段涉及标准、路线、订单、份额、利润和估值，仍然开放。

因此，对股票研究最有用的结论不是“2027 年 800V 板块必涨”，而是：

> **2027 前后，高密度 AI 机架将给高压直流供电带来第一次重要商业验证。投资机会将来自实际部署 MW、单 MW 价值量、供应商份额和利润率共同超预期，而不是来自“800V 概念”本身。**

这也给出了未来更新文章的规则：确定的趋势继续保留完整推理；未知结论不抢跑；发散方向保留为观察清单，等待订单与财务数据把它们逐一收敛。
