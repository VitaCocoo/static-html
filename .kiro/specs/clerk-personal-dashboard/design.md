# 设计文档

## 概述

店员端个人工作台是一个基于微信小程序的移动端应用，采用现代化的暗色科技风格界面设计。系统通过实时数据分析和AI智能反馈，为药店店员提供个性化的工作指导和绩效提升建议。

## 架构

### 系统架构

```mermaid
graph TB
    subgraph "前端层"
        A[微信小程序] --> B[UI组件库]
        B --> C[状态管理]
        C --> D[本地存储]
    end
    
    subgraph "API网关层"
        E[API Gateway] --> F[身份认证]
        F --> G[请求路由]
        G --> H[限流控制]
    end
    
    subgraph "业务服务层"
        I[用户服务] --> J[任务服务]
        J --> K[设备服务]
        K --> L[语音服务]
        L --> M[AI分析服务]
    end
    
    subgraph "数据层"
        N[Redis缓存] --> O[MySQL数据库]
        O --> P[文件存储]
        P --> Q[音频存储]
    end
    
    A --> E
    E --> I
    I --> N
```

### 技术栈

**前端技术栈:**
- 微信小程序原生框架
- Tailwind CSS (样式框架)
- Chart.js (数据可视化)
- Font Awesome (图标库)

**后端技术栈:**
- Node.js + Express.js (API服务)
- MySQL (关系型数据库)
- Redis (缓存和会话存储)
- 腾讯云COS (音频文件存储)

**AI服务:**
- 腾讯云ASR (语音识别)
- 自研NLP引擎 (语义分析)
- TensorFlow.js (客户端AI推理)

## 组件和接口

### 核心组件

#### 1. 任务监控组件 (TaskMonitor)

**职责:** 展示店员任务执行情况和绩效对比

**接口:**
```typescript
interface TaskMonitor {
  // 获取任务执行数据
  getTaskPerformance(clerkId: string, date: string): Promise<TaskPerformanceData>
  
  // 获取团队平均数据
  getTeamAverage(storeId: string, date: string): Promise<TeamAverageData>
  
  // 计算绩效对比
  calculateComparison(personal: number, teamAvg: number): ComparisonResult
}

interface TaskPerformanceData {
  taskId: string
  taskName: string
  executionRate: number
  trend: number // 环比变化
  category: 'weekly' | 'daily'
}

interface ComparisonResult {
  difference: number
  status: 'above' | 'below' | 'equal'
  color: 'green' | 'red' | 'gray'
}
```

#### 2. 语音分析组件 (VoiceAnalytics)

**职责:** 处理语音识别、金句提取和音频播放

**接口:**
```typescript
interface VoiceAnalytics {
  // 获取金句数据
  getGoldenQuotes(clerkId: string, date: string): Promise<GoldenQuote[]>
  
  // 播放音频
  playAudio(audioUrl: string): Promise<void>
  
  // 录制声纹
  recordVoiceprint(duration: number): Promise<VoiceprintResult>
  
  // 验证声纹质量
  validateVoiceprint(audioData: ArrayBuffer): Promise<QualityScore>
}

interface GoldenQuote {
  id: string
  content: string
  score: number
  timestamp: string
  context: string
  audioUrl: string
  techniques: string[]
}

interface VoiceprintResult {
  success: boolean
  quality: number
  recordTime: string
}
```

#### 3. 设备管理组件 (DeviceManager)

**职责:** 管理智能工牌设备连接和状态监控

**接口:**
```typescript
interface DeviceManager {
  // 获取设备状态
  getDeviceStatus(deviceId: string): Promise<DeviceStatus>
  
  // 绑定设备
  bindDevice(clerkId: string, deviceId: string): Promise<BindResult>
  
  // 解绑设备
  unbindDevice(clerkId: string, deviceId: string): Promise<boolean>
}

interface DeviceStatus {
  deviceId: string
  isOnline: boolean
  batteryLevel: number
  estimatedHours: number
  lastSeen: string
}
```

#### 4. AI教练组件 (AICoach)

**职责:** 提供个性化反馈和改进建议

**接口:**
```typescript
interface AICoach {
  // 生成个性化反馈
  generateFeedback(performanceData: TaskPerformanceData[]): Promise<FeedbackMessage>
  
  // 分析金句技巧
  analyzeTechniques(quote: GoldenQuote): Promise<TechniqueAnalysis>
  
  // 生成激励消息
  generateMotivation(context: MotivationContext): Promise<string>
}

interface FeedbackMessage {
  type: 'encouragement' | 'improvement' | 'achievement'
  message: string
  actionItems: string[]
}

interface TechniqueAnalysis {
  techniques: string[]
  explanation: string
  suggestions: string[]
}
```

### API接口设计

#### 认证接口
```
POST /api/auth/login
POST /api/auth/refresh
POST /api/auth/logout
```

#### 用户数据接口
```
GET /api/clerk/profile
PUT /api/clerk/profile
GET /api/clerk/performance/{date}
GET /api/clerk/team-comparison/{storeId}/{date}
```

#### 语音相关接口
```
GET /api/voice/golden-quotes/{clerkId}/{date}
POST /api/voice/voiceprint/upload
GET /api/voice/voiceprint/status
POST /api/voice/audio/play
```

#### 设备管理接口
```
GET /api/device/status/{deviceId}
POST /api/device/bind
DELETE /api/device/unbind/{deviceId}
GET /api/device/list/{clerkId}
```

## 数据模型

### 用户数据模型

```sql
-- 店员信息表
CREATE TABLE clerks (
    id VARCHAR(36) PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    store_id VARCHAR(36) NOT NULL,
    position VARCHAR(30) NOT NULL,
    phone VARCHAR(20),
    avatar_url VARCHAR(255),
    certification_status ENUM('certified', 'pending', 'none') DEFAULT 'none',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 任务绩效表
CREATE TABLE task_performance (
    id VARCHAR(36) PRIMARY KEY,
    clerk_id VARCHAR(36) NOT NULL,
    task_id VARCHAR(36) NOT NULL,
    date DATE NOT NULL,
    execution_rate DECIMAL(5,2) NOT NULL,
    execution_count INT DEFAULT 0,
    total_opportunities INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (clerk_id) REFERENCES clerks(id)
);

-- 金句记录表
CREATE TABLE golden_quotes (
    id VARCHAR(36) PRIMARY KEY,
    clerk_id VARCHAR(36) NOT NULL,
    content TEXT NOT NULL,
    score INT NOT NULL,
    timestamp DATETIME NOT NULL,
    context VARCHAR(100),
    audio_url VARCHAR(255),
    techniques JSON,
    date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (clerk_id) REFERENCES clerks(id)
);

-- 设备信息表
CREATE TABLE devices (
    id VARCHAR(36) PRIMARY KEY,
    device_sn VARCHAR(50) UNIQUE NOT NULL,
    clerk_id VARCHAR(36),
    is_online BOOLEAN DEFAULT FALSE,
    battery_level INT DEFAULT 100,
    last_seen TIMESTAMP,
    bind_time TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (clerk_id) REFERENCES clerks(id)
);

-- 声纹记录表
CREATE TABLE voiceprints (
    id VARCHAR(36) PRIMARY KEY,
    clerk_id VARCHAR(36) NOT NULL,
    quality_score INT NOT NULL,
    audio_url VARCHAR(255) NOT NULL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (clerk_id) REFERENCES clerks(id)
);
```

### 缓存数据结构

```typescript
// Redis缓存键设计
interface CacheKeys {
  // 用户会话
  userSession: `session:${userId}`
  
  // 设备状态 (TTL: 30秒)
  deviceStatus: `device:${deviceId}:status`
  
  // 任务绩效 (TTL: 1小时)
  taskPerformance: `performance:${clerkId}:${date}`
  
  // 团队平均数据 (TTL: 1小时)
  teamAverage: `team:${storeId}:${date}:avg`
  
  // 金句数据 (TTL: 6小时)
  goldenQuotes: `quotes:${clerkId}:${date}`
}

// 设备状态缓存结构
interface DeviceStatusCache {
  deviceId: string
  isOnline: boolean
  batteryLevel: number
  lastSeen: number // Unix timestamp
  estimatedHours: number
}
```

## 正确性属性

*属性是一个特征或行为，应该在系统的所有有效执行中保持为真——本质上是关于系统应该做什么的正式声明。属性作为人类可读规范和机器可验证正确性保证之间的桥梁。*

### 属性 1: 数据获取和显示完整性
*对于任何* 有效的店员ID和日期，当系统获取并显示数据时，返回的数据应该包含所有必需的字段（执行率、趋势、评分、时间戳等），且数据格式应该正确
**验证需求: 需求 1.1, 1.2, 2.2, 3.2, 4.2, 5.1, 5.2**

### 属性 2: 绩效对比计算准确性
*对于任何* 个人绩效值和团队平均值，当系统计算对比结果时，计算的差值和状态判断应该数学上正确，且可视化指标应该与计算结果一致
**验证需求: 需求 1.3**

### 属性 3: 条件渲染正确性
*对于任何* 给定的数据状态（绩效高低、设备在线离线、电量水平），当系统渲染UI元素时，显示的颜色、图标和提示信息应该与数据状态匹配
**验证需求: 需求 1.4, 1.5, 3.3, 3.4**

### 属性 4: 数据筛选和排序准确性
*对于任何* 金句数据集合，当系统筛选和排序时，返回的结果应该按照评分正确排序，且筛选条件应该被正确应用
**验证需求: 需求 2.1**

### 属性 5: 音频播放功能可用性
*对于任何* 有效的音频URL，当用户触发播放操作时，系统应该能够成功加载并播放音频，且播放状态应该正确更新
**验证需求: 需求 2.3**

### 属性 6: AI分析和反馈生成
*对于任何* 输入的对话内容或绩效数据，当AI系统生成反馈时，输出应该包含相关的技巧分析或建设性建议，且语言应该是正向和支持性的
**验证需求: 需求 2.4, 7.1, 7.2, 7.3, 7.5**

### 属性 7: 设备状态计算准确性
*对于任何* 设备电量数据，当系统计算剩余使用时间时，计算结果应该基于合理的功耗模型，且进度条显示应该与电量百分比匹配
**验证需求: 需求 3.5**

### 属性 8: 声纹录制和验证流程
*对于任何* 录制的音频数据，当系统进行质量验证时，质量评分应该基于音频特征计算，且低质量录制应该触发重新录制流程
**验证需求: 需求 4.1, 4.4**

### 属性 9: 响应式设计适配性
*对于任何* 支持的屏幕尺寸，当系统在移动设备上显示时，布局应该适配屏幕尺寸，字体大小和间距应该符合移动端可读性标准
**验证需求: 需求 6.1, 6.3**

### 属性 10: 交互反馈即时性
*对于任何* 用户交互操作（点击、导航、加载），当操作发生时，系统应该在合理时间内（<200ms）提供视觉反馈，且反馈应该与操作类型匹配
**验证需求: 需求 6.2, 6.4**

### 属性 11: 错误处理优雅性
*对于任何* 网络中断或加载失败情况，当系统遇到错误时，应该显示适当的错误提示而不是崩溃，且应该提供重试或替代操作选项
**验证需求: 需求 6.5**

### 属性 12: 成就展示一致性
*对于任何* 成就或徽章数据，当系统显示成就时，视觉元素应该与成就类型和等级一致，且应该包含适当的视觉强调效果
**验证需求: 需求 7.4**

### 属性 13: 会话安全管理
*对于任何* 用户会话，当执行登出操作时，所有会话数据应该被安全清除，且后续访问应该要求重新认证
**验证需求: 需求 5.5**

### 属性 14: 数据传输和存储安全性
*对于任何* 敏感数据传输和存储操作，当系统处理数据时，应该使用加密协议进行传输，存储的敏感数据应该被适当保护，且访问应该有权限控制和审计日志
**验证需求: 需求 8.1, 8.2, 8.3, 8.5**

## 错误处理

### 网络错误处理
- **连接超时**: 显示友好的超时提示，提供重试选项
- **网络中断**: 缓存关键数据，支持离线浏览
- **API错误**: 根据错误码显示相应的用户友好提示

### 设备错误处理
- **设备离线**: 显示离线状态，定期尝试重连
- **电量耗尽**: 提前警告，引导充电操作
- **连接失败**: 提供设备重新绑定指导

### 音频错误处理
- **录制失败**: 检查麦克风权限，提供权限申请指导
- **播放失败**: 检查音频文件完整性，提供重新下载选项
- **格式不支持**: 自动转换音频格式或提示用户

### 数据错误处理
- **数据为空**: 显示空状态页面，提供相关操作建议
- **数据格式错误**: 记录错误日志，显示通用错误提示
- **权限不足**: 显示权限说明，引导联系管理员

## 测试策略

### 双重测试方法

**单元测试**:
- 验证具体示例、边界情况和错误条件
- 测试组件的独立功能和集成点
- 重点关注具体的业务逻辑和边界情况

**属性测试**:
- 验证跨所有输入的通用属性
- 通过随机化实现全面的输入覆盖
- 每个属性测试最少运行100次迭代

### 属性测试配置

**测试框架**: 使用 fast-check (JavaScript属性测试库)

**测试标记格式**: 
```javascript
// Feature: clerk-personal-dashboard, Property 1: 数据获取和显示完整性
```

**属性测试要求**:
- 每个正确性属性必须由单个属性测试实现
- 最少100次迭代确保充分的随机化覆盖
- 每个测试必须引用其设计文档属性

### 测试覆盖范围

**前端测试**:
- 组件渲染测试
- 用户交互测试  
- 响应式设计测试
- 错误状态测试

**API测试**:
- 接口功能测试
- 数据验证测试
- 权限控制测试
- 性能测试

**集成测试**:
- 端到端用户流程测试
- 设备连接测试
- 音频录制播放测试
- 数据同步测试
