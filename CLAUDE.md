# CLAUDE.md - Qwen MCP Server

**Actor**: Qwen MCP Server (Slot 3)
**Score**: 8/10
**Revenue Target**: $300-$800/month
**Build Timeline**: 2 weeks (Week 5-6)

---

## Actor Overview

Cloud-hosted MCP server for Alibaba's Qwen models - specializing in Chinese language, coding, and cost-effective inference.

**Key Differentiation**:
- **No cloud-hosted Qwen MCP** - Only scattered GitHub implementations
- **Chinese language specialist** - Best-in-class Chinese performance
- **Coding strength** - Qwen-Coder 69.6% on SWE-Bench
- **10x cost advantage** - Cheaper than OpenAI/Claude
- **Enterprise backing** - 90,000+ Alibaba Cloud customers

**Challenge Context**: Part of Apify $1M Challenge
- Main repo: `/Users/rz/local-dev/apify-1m-challenge/`
- Validation: `/Users/rz/local-dev/apify-1m-challenge/VALIDATION-WRITEUP-QWEN-MCP.md`

---

## Technical Architecture

### Core Technology Stack
- **Language**: TypeScript
- **Framework**: Apify SDK
- **MCP Protocol**: @modelcontextprotocol/sdk
- **LLM API**: Alibaba Cloud Qwen API (DashScope)
- **Models**: Qwen-Max, Qwen-Plus, Qwen-Turbo, Qwen-Coder

### Repository Structure
```
~/local-dev/actors/qwen-mcp-server/
├── src/
│   ├── main.ts
│   ├── billing.ts
│   └── mcp-tools/
│       ├── chat.ts          # General chat
│       ├── coding.ts        # Qwen-Coder tool
│       └── chinese.ts       # Chinese language tasks
├── .actor/
│   ├── actor.json
│   └── pay_per_event.json
├── README.md
└── CLAUDE.md
```

### MCP Tools
1. **`qwen_chat`** - General purpose chat
2. **`qwen_code`** - Coding assistance (Qwen-Coder)
3. **`qwen_chinese`** - Chinese language tasks

**Billing**:
- Event: `qwen-api-call`
- Price: $0.01 per request

---

## Development Workflow

### Phase 1: Setup (Day 1-2)
1. **Install dependencies**:
   ```bash
   cd ~/local-dev/actors/qwen-mcp-server
   npm install
   npm install @modelcontextprotocol/sdk axios
   ```

2. **Get Alibaba API key**:
   - Sign up: https://dashscope.aliyun.com
   - Get DASHSCOPE_API_KEY
   - Store in Apify secrets

3. **Study reference**:
   - GitHub: MCP-server-Qwen_Max (66julienmartin)

### Phase 2: Implementation (Day 3-6)
- Implement all 3 MCP tools
- Handle Chinese character encoding
- Test Qwen-Coder performance

### Phase 3: Testing (Day 7-8)
- Test Chinese language (simplified, traditional)
- Test coding tasks (Python, JavaScript)
- Test multilingual scenarios

### Phase 4: Documentation (Day 9-12)
**README highlights**:
- Cost comparison (Qwen vs OpenAI/Claude)
- Chinese language use cases
- Coding examples (Qwen-Coder showcase)
- Integration with n8n, Zapier

---

## Quality Score Target

**Target**: 68+ (minimum 65)

**Key differentiators**:
- [ ] Comprehensive Chinese language examples
- [ ] Coding use cases (SWE-Bench results)
- [ ] Cost optimization guide
- [ ] Multilingual capabilities demo

---

## Success Metrics

**Week 6**: 50-100 MAU
**Month 3**: 150-300 MAU ($300-600/month)

---

## Key Challenges & Solutions

### Challenge 1: Geographic concentration (Asia)
**Solution**: Target Chinese developer communities, global cost-conscious users

### Challenge 2: Alibaba account setup (friction)
**Solution**: Detailed setup guide in README, video tutorial

### Challenge 3: GitHub competition
**Solution**: Emphasize cloud hosting, Apify quality, support

---

## Related Resources

- Qwen API Docs: https://help.aliyun.com/zh/model-studio/developer-reference/api-details
- Reference: https://github.com/66julienmartin/MCP-server-Qwen_Max
- Main Build Plan: `/Users/rz/local-dev/apify-1m-challenge/docs/guides/BUILD-PLAN.md`

---

**Current Phase**: Ready (Week 5-6)
**Last Updated**: November 15, 2025
