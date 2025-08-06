# LangSmith 数据集类型可视化对比

## 数据集类型对比图

```mermaid
graph TB
    subgraph "KV (Key-Value) 类型"
        KV_USE[复杂应用场景]
        KV_STRUCT[灵活键值对结构]
        KV_INPUT[多参数输入]
        KV_OUTPUT[结构化输出]
        KV_EVAL[自定义评估器]
        
        KV_USE --> KV_STRUCT
        KV_STRUCT --> KV_INPUT
        KV_STRUCT --> KV_OUTPUT
        KV_OUTPUT --> KV_EVAL
    end
    
    subgraph "LLM 类型"
        LLM_USE[文本补全场景]
        LLM_STRUCT[简单字符串结构]
        LLM_INPUT[单一文本输入]
        LLM_OUTPUT[文本输出]
        LLM_EVAL[文本相似度评估]
        
        LLM_USE --> LLM_STRUCT
        LLM_STRUCT --> LLM_INPUT
        LLM_STRUCT --> LLM_OUTPUT
        LLM_OUTPUT --> LLM_EVAL
    end
    
    subgraph "Chat 类型"
        CHAT_USE[对话系统场景]
        CHAT_STRUCT[消息列表结构]
        CHAT_INPUT[多轮对话输入]
        CHAT_OUTPUT[助手回复输出]
        CHAT_EVAL[对话质量评估]
        
        CHAT_USE --> CHAT_STRUCT
        CHAT_STRUCT --> CHAT_INPUT
        CHAT_STRUCT --> CHAT_OUTPUT
        CHAT_OUTPUT --> CHAT_EVAL
    end
```

## 数据结构对比图

```mermaid
flowchart LR
    subgraph "KV 数据结构"
        KV_DATA["{
            inputs: {
                param1: value1,
                param2: value2,
                paramN: valueN
            },
            outputs: {
                result1: output1,
                result2: output2
            }
        }"]
    end
    
    subgraph "LLM 数据结构"
        LLM_DATA["{
            inputs: {
                input: 'prompt text'
            },
            outputs: {
                output: 'completion text'
            }
        }"]
    end
    
    subgraph "Chat 数据结构"
        CHAT_DATA["{
            inputs: {
                messages: [
                    {role: 'system', content: '...'},
                    {role: 'user', content: '...'}
                ]
            },
            outputs: {
                messages: [
                    {role: 'assistant', content: '...'}
                ]
            }
        }"]
    end
```

## 应用场景选择流程图

```mermaid
flowchart TD
    START([选择数据集类型]) --> Q1{是否为对话系统？}
    
    Q1 -->|是| Q2{需要多轮交互？}
    Q1 -->|否| Q3{输入参数复杂？}
    
    Q2 -->|是| CHAT[选择 Chat 类型]
    Q2 -->|否| Q3
    
    Q3 -->|是| KV[选择 KV 类型]
    Q3 -->|否| Q4{是否为文本补全？}
    
    Q4 -->|是| LLM[选择 LLM 类型]
    Q4 -->|否| KV
    
    CHAT --> CHAT_DESC[支持角色区分<br/>多轮对话<br/>上下文保持]
    KV --> KV_DESC[最高灵活性<br/>复杂输入输出<br/>自定义评估]
    LLM --> LLM_DESC[简单直观<br/>快速上手<br/>文本补全]
```