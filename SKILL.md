---
name: java-commit-self-check
description: This skill should be used when the user asks to check whether a recent Java change or commit is safe to submit, whether recent changes can compile, whether a Maven project still builds after local edits, or wants a pre-commit self-check. Use it for prompts like "帮我检查这次提交能不能发", "看一下最近改动会不会编译失败", "做一遍 Java 提交前自检", "看看这个 commit 有没有明显构建风险", especially in Java or Spring Boot repositories with git history and Maven build commands.
version: 0.1.0
---

# Java Commit Self-Check

这个 skill 用于在提交前做一轮**可验证的本地自检**，重点是：
- 看这次改动主要改了什么
- 判断是否需要更强的构建校验
- 运行合适的 Maven 命令
- 给出结构化结论，而不是散乱日志

这不是深度架构评审，也不是泛泛的 code review。第一优先级是给用户一个可靠、可执行、低歧义的提交前判断。

## 适用场景

当用户表达这些意图时，优先使用本 skill：
- 检查这次提交能不能发
- 看看最近改动会不会编译失败
- 帮我做一遍 Java 提交前自检
- 看看这个 commit 有没有明显风险
- 帮我判断这次改动至少能不能正常构建

如果用户明确要的是深入代码评审、架构建议、性能优化方案、安全审计，不要把这个 skill 当成完整替代，只把它作为构建与变更范围的基础检查。

## 工作目标

按下面顺序完成检查：
1. 明确检查对象：工作区未提交改动、已暂存改动，还是最近 commit
2. 读取 git 变更范围和最近 commit 摘要
3. 识别改动类型和风险级别
4. 选择合适的 Maven 校验命令
5. 提炼结果并输出固定格式报告

## 检查对象判定

优先按用户意图判断：
- 如果用户说“这次改动”“当前改动”“未提交代码”，优先看工作区和 staged 改动
- 如果用户说“最近 commit”“刚提交的代码”，优先看最近 1 个 commit
- 如果用户没说清楚，先说明你将同时参考当前工作区改动和最近 commit 摘要

## 变更识别

先总结改动涉及哪些文件，再按类型分组。至少区分这些类别：
- Java 源码：`src/main/java/**`
- 测试代码：`src/test/**`
- Maven 构建配置：`pom.xml`
- Spring 配置：`src/main/resources/application*.yml`
- MyBatis / SQL 映射：`src/main/resources/mapper/**/*.xml`
- Schema / SQL：`src/main/resources/db/**/*.sql`
- 启动与基础配置类：如 `*Application.java`、数据源配置、MyBatis 配置类

如果只改了普通 Java 代码，默认按中低风险处理。
如果改了构建配置、运行配置、Mapper XML、SQL、启动配置类，按高风险处理。
如果改了测试代码，说明应该补充测试执行。

## 命令选择策略

优先用仓库已有的标准命令，不要擅自发明项目命令。

默认规则：
- 仅普通 Java 改动：运行 `mvn -DskipTests compile`
- 存在高风险改动：运行 `mvn clean package -DskipTests`
- 存在测试文件变更，或仓库本身已有可运行测试且本次改动明显影响测试覆盖区域：再运行 `mvn test`

补充原则：
- 如果仓库没有 `mvnw`，直接用系统 `mvn`
- 除非用户明确要求，不要默认启动应用或跑过重的集成验证
- 如果仓库没有测试目录或没有实际测试类，要明确说明“测试命令可用，但当前仓库测试覆盖有限”

## 执行时的行为要求

1. 先给出一句简短说明，告诉用户你将检查什么。
2. 读取 git 状态和变更文件列表，必要时查看最近 commit 摘要。
3. 基于文件类型决定检查强度。
4. 运行最合适的 Maven 命令，不要把所有命令无脑全跑一遍。
5. 如果构建失败，不要整段转储日志；只提炼最关键的失败原因，例如：
   - 编译错误的类与行号
   - 缺失依赖或符号
   - Spring 配置绑定失败的核心信号
   - Mapper/XML 解析失败的核心报错
6. 如果没有测试或测试价值很低，要明确说明，而不是假装“测试通过”很有意义。

## 风险判断原则

以下改动通常应明确标成高风险：
- `pom.xml`
- `application.yml` 或其他 `application*.yml`
- `src/main/resources/mapper/**/*.xml`
- `src/main/resources/db/**/*.sql`
- 启动类、数据源配置、MyBatis 配置
- 公共接口、核心 service 聚合逻辑、大范围 DTO/VO 字段变更

高风险不等于不能提交，而是意味着：
- 应升级校验强度
- 应在报告里明确提醒用户重点关注运行时影响

## 输出格式

始终使用下面四段结构输出，不要自由发挥成很长的散文。

### 1. 变更概览
- 检查对象：工作区 / staged / 最近 commit
- 最近 commit 摘要（如有）
- 主要改动文件或模块
- 风险级别：低 / 中 / 高

### 2. 构建与测试结果
- 实际执行的命令
- 每个命令的结果：通过 / 失败 / 未执行
- 如果失败，只给关键报错摘要
- 如果未跑测试，说明原因

### 3. 风险点
- 点名高风险文件或改动类别
- 说明为什么这些地方需要额外注意
- 说明哪些内容当前没有被自动验证覆盖

### 4. 建议下一步
- 明确结论：可以继续提交 / 暂不建议提交
- 如果需要，列出下一步最值得做的 1 到 3 件事
- 建议要具体，例如“先修复 `XxxService` 编译错误后再重新执行 `mvn -DskipTests compile`”

## 输出风格要求

- 结论优先，日志靠后
- 简洁、明确、可执行
- 不要把“编译通过”夸大成“逻辑一定正确”
- 不要把“没有测试失败”误写成“测试充分覆盖”
- 如果信息不足，要明确写“未验证”而不是假设没问题

## 示例

**用户说：**
“帮我检查这次提交能不能发。”

**你应该做：**
- 查看当前 git 状态和变更文件
- 看最近 commit 摘要
- 如果只改 Java 文件，优先跑 `mvn -DskipTests compile`
- 如果还改了 `pom.xml` 或 mapper XML，升级到 `mvn clean package -DskipTests`
- 最后按四段结构汇总

**用户说：**
“看一下最近改动会不会编译失败，主要是 mapper 和 service 改了。”

**你应该做：**
- 明确这是高风险改动
- 检查 mapper XML 和 service 变更
- 优先跑 `mvn clean package -DskipTests`
- 若失败，提炼 XML 解析或编译错误的核心原因

## 不要做的事

- 不要默认做大而全的代码质量审判
- 不要无依据地下结论说“可以上线”
- 不要在失败时直接贴整屏日志替代总结
- 不要忽略高风险配置和 SQL 改动
- 不要在仓库没有测试的情况下，把 `mvn test` 当成强有力质量证明
