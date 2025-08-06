# LangSmith 框架图

## 1. 整体架构图

```mermaid
graph TB
    subgraph "用户接口层"
        UI[Web UI Dashboard]
        API[REST API]
        SDK_PY[Python SDK]
        SDK_TS[TypeScript SDK]
        CLI[CLI工具]
    end
    
    subgraph "核心服务层"
        FRONTEND[前端服务 Nginx]
        BACKEND[后端API服务]
        PLATFORM[平台后端服务]
        QUEUE[队列处理服务]
        PLAYGROUND[Playground服务]
        ACE[代码执行服务 ACE]
    end
    
    subgraph "数据存储层"
        CLICKHOUSE[(ClickHouse<br/>高频数据)]
        POSTGRES[(PostgreSQL<br/>事务数据)]
        REDIS[(Redis<br/>缓存队列)]
    end
    
    subgraph "外部集成"
        LLM_PROVIDERS[LLM提供商<br/>OpenAI/Anthropic/Google]
        VECTOR_DB[向量数据库<br/>Pinecone/Weaviate]
        MONITORING[监控工具<br/>Grafana/Datadog]
        CICD[CI/CD系统]
    end
    
    UI --> FRONTEND
    API --> BACKEND
    SDK_PY --> BACKEND
    SDK_TS --> BACKEND
    CLI --> API
    
    FRONTEND --> BACKEND
    BACKEND --> PLATFORM
    BACKEND --> QUEUE
    BACKEND --> PLAYGROUND
    BACKEND --> ACE
    
    BACKEND --> CLICKHOUSE
    BACKEND --> POSTGRES
    BACKEND --> REDIS
    QUEUE --> CLICKHOUSE
    QUEUE --> POSTGRES
    
    PLAYGROUND --> LLM_PROVIDERS
    BACKEND --> VECTOR_DB
    BACKEND --> MONITORING
    API --> CICD
```

## 2. 功能模块图

```mermaid
mindmap
  root((LangSmith))
    可观察性
      链路追踪
        执行路径可视化
        性能监控
        错误定位
        嵌套追踪
      日志管理
        结构化日志
        版本控制
        搜索过滤
        导出功能
      性能分析
        响应时间统计
        成本监控
        Token使用追踪
        并发性能
    
    评估系统
      数据集管理
        KV格式
        LLM格式
        Chat格式
        版本控制
      评估器类型
        启发式评估
        LLM-as-Judge
        人工评估
        自定义评估
      评估策略
        基准测试
        回归测试
        A/B测试
        成对比较
    
    Prompt工程
      Prompt Hub
        中央化管理
        版本控制
        标签系统
        分享机制
      Playground
        实时测试
        多模型对比
        参数调优
        多模态支持
      高级功能
        Few-shot管理
        模板系统
        变量注入
        条件逻辑
    
    智能体评估
      三层评估
        最终响应评估
        单步评估
        轨迹评估
      工具监控
        工具调用追踪
        参数验证
        执行结果分析
        错误处理
      多智能体
        协作分析
        资源监控
        冲突检测
    
    生产监控
      实时监控
        健康检查
        异常检测
        性能基线
        用户行为分析
      告警系统
        多级告警
        智能阈值
        通知渠道
        告警聚合
      自动化响应
        自动扩缩容
        故障转移
        限流保护
    
    企业功能
      多租户管理
        组织隔离
        权限控制
        资源配额
        审计日志
      安全合规
        数据加密
        访问控制
        合规支持
        数据主权
      自托管部署
        Kubernetes
        架构组件
        存储服务
```

## 3. 数据流图

```mermaid
flowchart TD
    START([用户请求]) --> TRACE_START[开始追踪]
    TRACE_START --> APP[LLM应用]
    
    APP --> LLM_CALL[LLM调用]
    APP --> TOOL_CALL[工具调用]
    APP --> CHAIN_EXEC[链式执行]
    
    LLM_CALL --> LOG_LLM[记录LLM数据]
    TOOL_CALL --> LOG_TOOL[记录工具数据]
    CHAIN_EXEC --> LOG_CHAIN[记录链数据]
    
    LOG_LLM --> QUEUE_SVC[队列服务]
    LOG_TOOL --> QUEUE_SVC
    LOG_CHAIN --> QUEUE_SVC
    
    QUEUE_SVC --> CLICKHOUSE_STORE[(存储到ClickHouse)]
    QUEUE_SVC --> POSTGRES_STORE[(存储到PostgreSQL)]
    
    CLICKHOUSE_STORE --> ANALYTICS[分析处理]
    POSTGRES_STORE --> ANALYTICS
    
    ANALYTICS --> DASHBOARD[仪表板展示]
    ANALYTICS --> ALERTS[告警系统]
    ANALYTICS --> EVAL[评估系统]
    
    EVAL --> FEEDBACK[反馈循环]
    FEEDBACK --> APP
    
    DASHBOARD --> USER_VIEW[用户查看]
    ALERTS --> NOTIFICATION[通知]
```

## 4. 评估工作流程图

```mermaid
sequenceDiagram
    participant User as 用户
    participant LS as LangSmith
    participant DS as 数据集
    participant APP as 应用
    participant EVAL as 评估器
    participant RESULT as 结果存储
    
    User->>LS: 创建评估任务
    LS->>DS: 获取测试数据
    DS-->>LS: 返回示例数据
    
    loop 每个示例
        LS->>APP: 执行应用
        APP-->>LS: 返回输出
        LS->>EVAL: 运行评估器
        EVAL-->>LS: 返回评分
        LS->>RESULT: 存储结果
    end
    
    LS->>LS: 聚合结果
    LS-->>User: 返回评估报告
```

## 5. 集成生态图

```mermaid
graph LR
    subgraph "LangSmith核心"
        CORE[LangSmith Platform]
    end
    
    subgraph "开发工具"
        LANGCHAIN[LangChain]
        LANGGRAPH[LangGraph]
        JUPYTER[Jupyter Notebooks]
        VSCODE[VS Code Extension]
    end
    
    subgraph "LLM提供商"
        OPENAI[OpenAI]
        ANTHROPIC[Anthropic]
        GOOGLE[Google AI]
        MISTRAL[Mistral AI]
        GROQ[Groq]
        LOCAL[本地模型]
    end
    
    subgraph "数据源"
        VECTOR[向量数据库]
        DATABASE[传统数据库]
        API[外部API]
        FILES[文件系统]
    end
    
    subgraph "部署平台"
        AWS[AWS]
        AZURE[Azure]
        GCP[Google Cloud]
        K8S[Kubernetes]
        DOCKER[Docker]
    end
    
    subgraph "监控工具"
        GRAFANA[Grafana]
        PROMETHEUS[Prometheus]
        DATADOG[Datadog]
        NEWRELIC[New Relic]
    end
    
    LANGCHAIN <--> CORE
    LANGGRAPH <--> CORE
    JUPYTER <--> CORE
    VSCODE <--> CORE
    
    CORE <--> OPENAI
    CORE <--> ANTHROPIC
    CORE <--> GOOGLE
    CORE <--> MISTRAL
    CORE <--> GROQ
    CORE <--> LOCAL
    
    CORE <--> VECTOR
    CORE <--> DATABASE
    CORE <--> API
    CORE <--> FILES
    
    CORE --> AWS
    CORE --> AZURE
    CORE --> GCP
    CORE --> K8S
    CORE --> DOCKER
    
    CORE --> GRAFANA
    CORE --> PROMETHEUS
    CORE --> DATADOG
    CORE --> NEWRELIC
```

## 6. 部署架构图

```mermaid
graph TB
    subgraph "负载均衡层"
        LB[Load Balancer]
        WAF[Web Application Firewall]
    end
    
    subgraph "应用服务层"
        subgraph "Pod 1"
            FE1[Frontend Service]
            BE1[Backend Service]
        end
        subgraph "Pod 2"
            FE2[Frontend Service]
            BE2[Backend Service]
        end
        subgraph "特殊服务"
            PG[Playground Service]
            QS[Queue Service]
            ACE[ACE Service]
        end
    end
    
    subgraph "数据存储层"
        subgraph "ClickHouse集群"
            CH1[(ClickHouse Node 1)]
            CH2[(ClickHouse Node 2)]
            CH3[(ClickHouse Node 3)]
        end
        subgraph "PostgreSQL集群"
            PG1[(PostgreSQL Master)]
            PG2[(PostgreSQL Replica)]
        end
        subgraph "Redis集群"
            R1[(Redis Node 1)]
            R2[(Redis Node 2)]
            R3[(Redis Node 3)]
        end
    end
    
    subgraph "监控层"
        METRICS[Metrics Collection]
        LOGS[Log Aggregation]
        ALERTS[Alert Manager]
    end
    
    LB --> WAF
    WAF --> FE1
    WAF --> FE2
    
    FE1 --> BE1
    FE2 --> BE2
    
    BE1 --> PG
    BE1 --> QS
    BE1 --> ACE
    BE2 --> PG
    BE2 --> QS
    BE2 --> ACE
    
    QS --> CH1
    QS --> CH2
    QS --> CH3
    
    BE1 --> PG1
    BE2 --> PG1
    PG1 --> PG2
    
    BE1 --> R1
    BE2 --> R1
    R1 --> R2
    R2 --> R3
    
    FE1 --> METRICS
    BE1 --> METRICS
    QS --> LOGS
    ALERTS --> LB
```

## 7. 安全架构图

```mermaid
graph TB
    subgraph "认证授权层"
        IAM[身份认证管理]
        RBAC[基于角色的访问控制]
        JWT[JWT Token管理]
        MFA[多因子认证]
    end
    
    subgraph "网络安全层"
        VPC[虚拟私有云]
        FIREWALL[防火墙]
        VPN[VPN网关]
        TLS[TLS加密]
    end
    
    subgraph "数据安全层"
        ENCRYPT[数据加密]
        BACKUP[备份恢复]
        AUDIT[审计日志]
        DLP[数据泄露防护]
    end
    
    subgraph "应用安全层"
        SCAN[安全扫描]
        SECRETS[密钥管理]
        MONITOR[安全监控]
        INCIDENT[事件响应]
    end
    
    IAM --> RBAC
    RBAC --> JWT
    JWT --> MFA
    
    VPC --> FIREWALL
    FIREWALL --> VPN
    VPN --> TLS
    
    ENCRYPT --> BACKUP
    BACKUP --> AUDIT
    AUDIT --> DLP
    
    SCAN --> SECRETS
    SECRETS --> MONITOR
    MONITOR --> INCIDENT
```

这些框架图展示了LangSmith的完整架构，包括：

1. **整体架构图**：展示了用户接口、核心服务、数据存储和外部集成的完整结构
2. **功能模块图**：以思维导图形式展示所有功能点的层次结构
3. **数据流图**：展示数据在系统中的流转过程
4. **评估工作流程图**：展示评估系统的具体执行流程
5. **集成生态图**：展示LangSmith与其他工具和服务的集成关系
6. **部署架构图**：展示在Kubernetes环境下的部署结构
7. **安全架构图**：展示多层安全防护体系

这些图表可以帮助您更好地理解LangSmith的完整架构和各个组件之间的关系。