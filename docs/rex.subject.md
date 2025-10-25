# Rex MCP Server - Project Specification

## Overview

**Rex** is a Model Context Protocol (MCP) server that provides a curated collection of battle-tested, high-quality prompts accessible to LLMs through tool usage. Unlike traditional MCP servers that wrap external APIs, Rex serves as a prompt engineering toolkit that helps LLMs perform complex analytical and creative tasks by providing structured, comprehensive prompt templates.

### Core Concept

Rex transforms expert-level prompt engineering into easily accessible tools. When an LLM needs to perform a sophisticated task (like comprehensive code review, architecture analysis, documentation generation, etc.), Rex provides the scaffolding, context gathering, and prompt structure to ensure high-quality, consistent results.

### Name Origin

**Rex** (Latin for "king") represents the authoritative, battle-tested nature of the prompts it provides - prompts that have been refined through real-world usage to deliver exceptional results.

---

## Project Goals

1. **Democratize Expert Prompts**: Make sophisticated prompt patterns accessible through simple tool calls
2. **Ensure Consistency**: Standardize how complex tasks are performed across different contexts
3. **Enable Extensibility**: Provide a framework for easily adding new prompt-based tools
4. **Promote Best Practices**: Encode expert knowledge about code review, analysis, and documentation into reusable tools

---

## Core Architecture

### Tool Structure

Each Rex tool follows this pattern:

```
User Request → Rex Tool → Context Gathering → Prompt Generation → LLM Execution → Structured Output
```

**Key Components:**
1. **Context Gathering**: Collect relevant information (files, diffs, metadata)
2. **Intelligent Filtering**: Ignore non-relevant files based on project type
3. **Prompt Assembly**: Construct comprehensive prompts with gathered context
4. **Execution**: Return prompt to LLM for execution
5. **Output Formatting**: Structure results in standardized formats (Markdown tables, JSON, etc.)

### Transport

Rex will use **stdio transport** for maximum compatibility with Claude Desktop and other MCP clients.

---

## Initial Tool: Code Review (`rex_code_review`)

### Purpose

Perform comprehensive, expert-level code reviews by analyzing branch diffs with context-aware filtering and structured output.

### Tool Signature

```typescript
{
  name: "rex_code_review",
  description: "Perform a comprehensive code review comparing current branch to main branch. Returns a detailed markdown report with findings organized by severity, impact, and estimated fix time.",
  inputSchema: {
    currentBranch: string,      // Current branch to review (default: current git branch)
    baseBranch: string,         // Branch to compare against (default: "main")
    scope?: "all" | "staged" | "modified",  // What to review
    maxFiles?: number,          // Limit files reviewed (default: 50)
    includePatterns?: string[], // Additional file patterns to include
    excludePatterns?: string[], // Additional file patterns to exclude
    reviewDepth?: "quick" | "standard" | "thorough",  // Review intensity
    outputFormat?: "markdown" | "json"  // Output format
  }
}
```

### Workflow

1. **Git Context Gathering**
   - Detect current branch (if not specified)
   - Identify base branch (default: main/master)
   - Get diff between branches using `git diff baseBranch...currentBranch`
   - Collect commit messages for context

2. **Intelligent Filtering**
   - Auto-detect project type (package.json → npm, requirements.txt → Python, etc.)
   - Apply project-specific ignore patterns:
     - **npm/Node**: `package-lock.json`, `yarn.lock`, `node_modules/**`
     - **Python**: `poetry.lock`, `Pipfile.lock`, `*.pyc`, `__pycache__/**`
     - **General**: `*.min.js`, `*.map`, `dist/**`, `build/**`, `.env*`
   - Respect `.gitignore` patterns
   - Apply user-specified include/exclude patterns

3. **Context Analysis**
   - Count total files changed
   - Calculate lines added/removed
   - Identify file types and languages
   - Extract relevant code sections (not entire files)

4. **Prompt Generation**

   Construct comprehensive code review prompt:
   ```
   You are performing a comprehensive code review. Analyze the following changes:

   **Branch Information:**
   - Current Branch: {currentBranch}
   - Base Branch: {baseBranch}
   - Files Changed: {fileCount}
   - Lines Added: {linesAdded}, Removed: {linesRemoved}

   **Commit Context:**
   {commitMessages}

   **Changes to Review:**
   {filteredDiff}

   **Review Guidelines:**
   - Focus on: bugs, security issues, performance problems, maintainability concerns
   - Consider: code style, best practices, potential edge cases
   - Evaluate: test coverage, documentation, error handling
   - Assess: architectural decisions and design patterns

   **Output Format:**
   Provide findings in a markdown table with these columns:
   | Location | Issue | Severity (1-5) | Impact (1-5) | Category | Estimated Fix Time | Recommendation |

   **Severity Scale:**
   5 = Critical (security, data loss, crashes)
   4 = High (major bugs, poor performance)
   3 = Medium (maintainability, minor bugs)
   2 = Low (style, minor improvements)
   1 = Nitpick (suggestions, preferences)

   **Impact Scale:**
   5 = Affects entire system/many users
   4 = Affects major feature/some users
   3 = Affects specific feature/few users
   2 = Affects edge cases/single user
   1 = Minimal user impact

   After the table, provide:
   1. **Summary**: Overall assessment (2-3 sentences)
   2. **Critical Issues**: Must-fix items before merge
   3. **Recommendations**: Suggested improvements
   4. **Positive Notes**: What was done well
   ```

5. **Output Formatting**

   **Markdown Output** (default):
   ```markdown
   # Code Review Report

   **Branch:** feature/new-auth → main
   **Date:** 2025-10-25
   **Files Changed:** 12
   **Lines:** +450 / -120

   ## Findings

   | Location | Issue | Severity | Impact | Category | Est. Time | Recommendation |
   |----------|-------|----------|--------|----------|-----------|----------------|
   | auth/login.ts:45 | No rate limiting on login endpoint | 5 | 5 | Security | 2h | Add rate limiting middleware |
   | utils/validator.ts:23 | Regex vulnerable to ReDoS | 4 | 4 | Security | 1h | Use tested regex or library |

   ## Summary
   The authentication feature is well-structured with good test coverage. However, critical security issues must be addressed before merging.

   ## Critical Issues
   1. Add rate limiting to prevent brute force attacks
   2. Fix ReDoS vulnerability in email validator

   ## Recommendations
   - Consider adding 2FA support infrastructure
   - Extract validation logic into shared module

   ## Positive Notes
   - Excellent test coverage (95%)
   - Clear, readable code structure
   - Good error handling patterns
   ```

   **JSON Output** (when requested):
   ```json
   {
     "metadata": {
       "currentBranch": "feature/new-auth",
       "baseBranch": "main",
       "reviewDate": "2025-10-25",
       "filesChanged": 12,
       "linesAdded": 450,
       "linesRemoved": 120
     },
     "findings": [
       {
         "location": "auth/login.ts:45",
         "issue": "No rate limiting on login endpoint",
         "severity": 5,
         "impact": 5,
         "category": "Security",
         "estimatedFixTime": "2h",
         "recommendation": "Add rate limiting middleware"
       }
     ],
     "summary": "...",
     "criticalIssues": [...],
     "recommendations": [...],
     "positiveNotes": [...]
   }
   ```

### Error Handling

**Clear, actionable error messages:**

- `No git repository found` → "This tool requires a git repository. Initialize with 'git init' or navigate to a git repository."
- `Branch 'xyz' not found` → "Branch 'xyz' doesn't exist. Available branches: [list]. Specify an existing branch or use current branch (default)."
- `No changes detected` → "No differences found between {currentBranch} and {baseBranch}. The branches are identical."
- `Diff too large` → "Change set exceeds limit ({maxFiles} files). Use scope='staged' or specify includePatterns to narrow the review."

### Tool Annotations

```typescript
{
  readOnlyHint: true,        // Only reads git data, doesn't modify
  destructiveHint: false,    // No destructive operations
  idempotentHint: true,      // Same inputs = same outputs
  openWorldHint: false       // No external API calls
}
```

---

## Developer Mode (`rex_dev_mode`)

### Purpose

An interactive wizard that guides developers through adding new prompt-based tools to Rex, ensuring consistency and quality.

### Tool Signature

```typescript
{
  name: "rex_dev_mode",
  description: "Launch an interactive wizard to create a new prompt-based tool for Rex. Guides through tool definition, prompt design, and testing.",
  inputSchema: {
    action: "create" | "list" | "test" | "export",
    toolName?: string,           // For create/test actions
    interactive?: boolean        // Run in interactive mode (default: true)
  }
}
```

### Workflow: Create New Tool

When `action: "create"` is invoked, the wizard guides through these steps:

#### Step 1: Tool Definition
```
🔧 Rex Developer Mode - Create New Tool

Tool Name: [e.g., "architecture_analysis"]
Description: [One-line description of what this tool does]
Category: [code_quality | documentation | analysis | generation | other]
```

#### Step 2: Input Schema Design
```
📋 Define Input Parameters

Parameter 1:
  Name: [e.g., "targetPath"]
  Type: [string | number | boolean | array | object]
  Required: [yes/no]
  Description: [What this parameter does]
  Default: [optional default value]

Add another parameter? [y/n]
```

#### Step 3: Context Gathering Strategy
```
🔍 Define Context Gathering

What information does this tool need to collect?
[x] File contents
[ ] Git history
[ ] Directory structure
[ ] External data
[ ] User input only

File patterns to include: [e.g., "src/**/*.ts"]
File patterns to exclude: [e.g., "**/*.test.ts"]
Max files to process: [default: 50]
```

#### Step 4: Prompt Template Design
```
✍️  Design Prompt Template

Enter your prompt template (use {variableName} for parameters):

────────────────────────────────────────
You are analyzing the architecture of {targetPath}.

Context:
{gatheredContext}

Please analyze:
1. ...
2. ...

Output format:
...
────────────────────────────────────────

Variables available: {targetPath}, {gatheredContext}
```

#### Step 5: Output Format Definition
```
📤 Define Output Format

Output type: [markdown | json | text]
Include sections:
  [ ] Summary
  [ ] Findings Table
  [ ] Recommendations
  [ ] Metrics/Stats

Custom format? [y/n]
```

#### Step 6: Validation & Testing
```
🧪 Test Your Tool

Generated tool configuration:
────────────────────────────────────────
{
  "name": "architecture_analysis",
  "description": "...",
  "inputSchema": {...},
  "contextGathering": {...},
  "promptTemplate": "...",
  "outputFormat": "markdown"
}
────────────────────────────────────────

Actions:
1. Test with sample input
2. Save to Rex
3. Edit configuration
4. Cancel

Choose action: [1-4]
```

#### Step 7: Code Generation

The wizard generates:

**Tool Implementation** (`src/tools/architecture_analysis.ts`):
```typescript
import { Tool } from '@modelcontextprotocol/sdk/types.js';
import { gatherContext } from '../utils/context.js';
import { formatOutput } from '../utils/formatting.js';

export const architectureAnalysisTool: Tool = {
  name: 'rex_architecture_analysis',
  description: '...',
  inputSchema: {
    type: 'object',
    properties: { /* generated schema */ },
    required: [ /* ... */ ]
  },
  annotations: {
    readOnlyHint: true,
    destructiveHint: false,
    idempotentHint: true,
    openWorldHint: false
  }
};

export async function executeArchitectureAnalysis(params: any) {
  // Generated implementation
  const context = await gatherContext({
    patterns: { /* ... */ },
    maxFiles: 50
  });

  const prompt = generatePrompt(params, context);

  return formatOutput({
    type: 'markdown',
    content: prompt,
    sections: { /* ... */ }
  });
}
```

**Test File** (`tests/architecture_analysis.test.ts`):
```typescript
import { test } from 'node:test';
import { strict as assert } from 'assert';
import { executeArchitectureAnalysis } from '../src/tools/architecture_analysis.js';

test('architecture_analysis - basic execution', async () => {
  const result = await executeArchitectureAnalysis({
    targetPath: './test-fixtures/sample-project'
  });

  assert.ok(result.includes('# Architecture Analysis'));
  assert.ok(result.length > 100);
});
```

**Documentation** (`docs/tools/architecture_analysis.md`):
```markdown
# Architecture Analysis Tool

## Purpose
Analyze the architecture of a codebase...

## Usage
...

## Examples
...
```

### Wizard Actions

**List Tools** (`action: "list"`):
```
📚 Rex Tools

Code Quality:
  ✓ rex_code_review - Comprehensive code review with structured findings

Documentation:
  (no tools yet)

Analysis:
  (no tools yet)

Total: 1 tool(s)
```

**Test Tool** (`action: "test"`):
```
🧪 Test Tool: rex_code_review

Enter test parameters (JSON):
{
  "currentBranch": "feature/test",
  "baseBranch": "main"
}

Running test...
✓ Test completed successfully (2.3s)

Output preview:
────────────────────────────────────────
# Code Review Report
...
────────────────────────────────────────

Save output to file? [y/n]
```

**Export Tool** (`action: "export"`):
```
📦 Export Tool Configuration

Tool: rex_code_review
Format: [json | yaml]
Include: [x] Schema [ ] Implementation [x] Tests [ ] Docs

Export location: ./exports/rex_code_review_config.json

✓ Exported successfully
```

---

## Future Tool Ideas

### 1. `rex_security_audit`
- Scan codebase for common security vulnerabilities
- Check dependencies for known CVEs
- Analyze authentication/authorization patterns
- Output: Security report with CVSS scores

### 2. `rex_test_suggestions`
- Analyze code and identify untested paths
- Suggest test cases based on complexity
- Generate test templates
- Output: Test plan with priorities

### 3. `rex_documentation_generator`
- Generate comprehensive documentation from code
- Create API documentation
- Generate README sections
- Output: Markdown documentation

### 4. `rex_refactor_analysis`
- Identify code duplication
- Suggest refactoring opportunities
- Analyze complexity metrics
- Output: Refactoring recommendations

### 5. `rex_dependency_review`
- Analyze dependency updates
- Check for breaking changes
- Assess upgrade impact
- Output: Upgrade impact report

### 6. `rex_performance_analysis`
- Identify performance bottlenecks
- Suggest optimization opportunities
- Analyze algorithmic complexity
- Output: Performance optimization guide

---

## Technical Implementation

### Language Choice: **TypeScript/Node.js**

**Rationale:**
- Strong typing with Zod schemas
- Excellent git integration via `simple-git`
- Rich ecosystem for file processing
- Native async/await support
- Easy to build and distribute

### Project Structure

```
rex/
├── src/
│   ├── index.ts                 # Server entry point
│   ├── tools/
│   │   ├── code_review.ts       # Code review tool
│   │   ├── dev_mode.ts          # Developer mode wizard
│   │   └── index.ts             # Tool registry
│   ├── utils/
│   │   ├── git.ts               # Git operations
│   │   ├── context.ts           # Context gathering
│   │   ├── filtering.ts         # File filtering logic
│   │   ├── formatting.ts        # Output formatting
│   │   └── prompts.ts           # Prompt templates
│   ├── templates/
│   │   ├── code_review.ts       # Code review prompt template
│   │   └── tool_template.ts     # Template for new tools
│   └── types/
│       └── index.ts             # Shared type definitions
├── tests/
│   ├── fixtures/                # Test fixtures
│   ├── code_review.test.ts
│   └── dev_mode.test.ts
├── docs/
│   ├── tools/                   # Tool documentation
│   │   ├── code_review.md
│   │   └── dev_mode.md
│   └── development.md           # Development guide
├── package.json
├── tsconfig.json
└── README.md
```

### Dependencies

**Core:**
- `@modelcontextprotocol/sdk` - MCP SDK
- `zod` - Schema validation
- `simple-git` - Git operations

**Utilities:**
- `ignore` - .gitignore parsing
- `minimatch` - Glob pattern matching
- `fast-glob` - Fast file globbing
- `chalk` - Terminal colors (for dev mode)

**Development:**
- `typescript` - TypeScript compiler
- `@types/node` - Node.js type definitions
- `tsx` - TypeScript execution
- `vitest` - Testing framework

### Key Utilities

#### Git Operations (`src/utils/git.ts`)

```typescript
export async function getBranchDiff(
  baseBranch: string,
  currentBranch: string,
  options?: DiffOptions
): Promise<BranchDiff> {
  // Get diff using simple-git
  // Parse and structure diff output
  // Apply filtering
  // Return structured diff
}

export async function detectProjectType(repoPath: string): Promise<ProjectType> {
  // Detect project type from files
  // Return: 'npm' | 'python' | 'rust' | 'go' | 'java' | 'unknown'
}

export async function getIgnorePatterns(projectType: ProjectType): Promise<string[]> {
  // Return project-specific ignore patterns
}
```

#### Context Gathering (`src/utils/context.ts`)

```typescript
export async function gatherContext(options: ContextOptions): Promise<Context> {
  // Collect files based on patterns
  // Read and structure content
  // Apply size limits
  // Return structured context
}

export function estimateTokenCount(content: string): number {
  // Rough token estimation
  // Used to respect context limits
}
```

#### Filtering (`src/utils/filtering.ts`)

```typescript
export function createFileFilter(
  projectType: ProjectType,
  includePatterns?: string[],
  excludePatterns?: string[]
): FileFilter {
  // Combine project-specific + user patterns
  // Return filter function
}

export function shouldIncludeFile(
  filePath: string,
  filter: FileFilter
): boolean {
  // Apply filter rules
  // Return true/false
}
```

#### Formatting (`src/utils/formatting.ts`)

```typescript
export function formatMarkdownTable(
  headers: string[],
  rows: string[][]
): string {
  // Generate aligned markdown table
}

export function formatCodeReviewReport(
  findings: Finding[],
  metadata: ReviewMetadata
): string {
  // Generate complete markdown report
}

export function formatJSON(data: any): string {
  // Pretty-print JSON
}
```

---

## Quality Standards

### Input Validation
- All parameters validated with Zod schemas
- Clear error messages for invalid inputs
- Sensible defaults for optional parameters

### Error Handling
- Graceful handling of git errors
- Clear, actionable error messages
- Proper error types and codes
- Never crash - always return useful feedback

### Performance
- Respect token/context limits
- Efficient file filtering (don't read unnecessary files)
- Stream large outputs when possible
- Implement timeouts for long operations

### Documentation
- Comprehensive tool descriptions
- Parameter examples in schemas
- Usage examples in README
- Clear error message documentation

### Testing
- Unit tests for all utilities
- Integration tests for tools
- Test fixtures for realistic scenarios
- Test edge cases and error conditions

---

## Success Metrics

### Quality Indicators
- ✅ Tools produce consistent, high-quality outputs
- ✅ Error messages are clear and actionable
- ✅ Performance is acceptable for typical repos
- ✅ Code is well-documented and maintainable

### User Experience
- ✅ Natural language requests map clearly to tools
- ✅ Output formats are useful and well-structured
- ✅ Developer mode makes adding tools easy
- ✅ Tool behavior is predictable and reliable

### Technical Excellence
- ✅ Full TypeScript type coverage
- ✅ Comprehensive test coverage (>80%)
- ✅ Follows MCP best practices
- ✅ Clean, modular architecture

---

## Development Phases

### Phase 1: Foundation (Week 1)
- [ ] Set up project structure
- [ ] Implement core utilities (git, filtering, formatting)
- [ ] Create basic MCP server skeleton
- [ ] Write unit tests for utilities

### Phase 2: Code Review Tool (Week 2)
- [ ] Implement `rex_code_review` tool
- [ ] Add intelligent project detection
- [ ] Create prompt templates
- [ ] Test with real repositories
- [ ] Write tool documentation

### Phase 3: Developer Mode (Week 3)
- [ ] Implement `rex_dev_mode` wizard
- [ ] Create tool template system
- [ ] Add interactive prompts
- [ ] Test tool creation workflow
- [ ] Write developer guide

### Phase 4: Polish & Release (Week 4)
- [ ] Comprehensive testing
- [ ] Performance optimization
- [ ] Documentation completion
- [ ] Create usage examples
- [ ] Prepare for distribution

### Phase 5: Expansion (Ongoing)
- [ ] Add more prompt-based tools
- [ ] Gather user feedback
- [ ] Refine existing tools
- [ ] Build tool library

---

## Installation & Usage

### For End Users

```bash
# Install Rex
npm install -g @rex/mcp-server

# Configure in Claude Desktop
# Add to claude_desktop_config.json:
{
  "mcpServers": {
    "rex": {
      "command": "rex",
      "transport": "stdio"
    }
  }
}
```

### For Developers

```bash
# Clone and setup
git clone https://github.com/your-org/rex.git
cd rex
npm install

# Development mode
npm run dev

# Run tests
npm test

# Build
npm run build

# Launch developer mode
npm run dev-mode
```

---

## Example Usage Scenarios

### Scenario 1: Code Review Before PR

```
User: "Can you have Rex review my code?"

Claude: I'll use the Rex code review tool to analyze your changes.

[Calls rex_code_review tool]
[Tool gathers diff, filters files, generates prompt]
[Claude receives comprehensive review prompt and executes it]

Claude: I've completed a thorough code review. Here's the report:

# Code Review Report

**Branch:** feature/user-auth → main
**Date:** 2025-10-25
**Files Changed:** 8
**Lines:** +320 / -45

## Findings

| Location | Issue | Severity | Impact | Category | Est. Time | Recommendation |
|----------|-------|----------|--------|----------|-----------|----------------|
| src/auth/login.ts:34 | No input sanitization | 5 | 5 | Security | 1h | Add input validation |
| src/db/users.ts:89 | SQL injection possible | 5 | 5 | Security | 2h | Use parameterized queries |
| src/utils/hash.ts:12 | Using MD5 for passwords | 4 | 5 | Security | 3h | Switch to bcrypt/argon2 |

## Summary
The authentication implementation has critical security vulnerabilities that must be addressed immediately before merging.

## Critical Issues
1. Add input sanitization to prevent XSS attacks
2. Fix SQL injection vulnerability using parameterized queries
3. Replace MD5 with secure password hashing algorithm

You can find the full report above. These are blocking issues that should be fixed before merging.
```

### Scenario 2: Adding a New Tool

```
User: "I want to add a new tool to Rex that analyzes test coverage"

Claude: I'll use Rex's developer mode to help you create this tool.

[Calls rex_dev_mode with action: "create"]

Claude: Let's create your test coverage analysis tool.

🔧 Rex Developer Mode - Create New Tool

I'll guide you through the process. First, let's define the tool:

Tool Name: test_coverage_analysis
Description: Analyze test coverage and identify untested code paths
Category: code_quality

Now, let's define the input parameters:

Parameter 1:
  Name: targetPath
  Type: string
  Required: yes
  Description: Path to analyze (directory or file)

Parameter 2:
  Name: coverageThreshold
  Type: number
  Required: no
  Default: 80
  Description: Minimum acceptable coverage percentage

[Wizard continues through all steps]

✅ Tool created successfully!

Files generated:
- src/tools/test_coverage_analysis.ts
- tests/test_coverage_analysis.test.ts
- docs/tools/test_coverage_analysis.md

Run `npm test` to verify the tool works correctly.
```

### Scenario 3: Exploring Available Tools

```
User: "What tools does Rex provide?"

Claude: Let me check the available Rex tools.

[Calls rex_dev_mode with action: "list"]

📚 Rex Tools

Code Quality:
  ✓ rex_code_review - Comprehensive code review with structured findings
  ✓ rex_security_audit - Security vulnerability scanning and analysis
  ✓ rex_test_coverage_analysis - Test coverage analysis

Documentation:
  ✓ rex_documentation_generator - Generate comprehensive docs from code

Analysis:
  ✓ rex_architecture_analysis - Analyze codebase architecture
  ✓ rex_dependency_review - Review and analyze dependencies

Total: 6 tool(s)

Rex currently provides 6 tools across code quality, documentation, and analysis. Would you like to use any of these?
```

---

## Distinguishing Features

### 1. Prompt-First Design
Unlike typical MCP servers that wrap APIs, Rex is built around expert prompt templates, making it a "prompt engineering as a service" tool.

### 2. Context Intelligence
Rex automatically gathers relevant context (diffs, files, metadata) and filters intelligently based on project type, ensuring LLMs receive high-signal information.

### 3. Self-Extensible
The developer mode (`rex_dev_mode`) makes Rex self-improving - users can easily add new tools following the same patterns and quality standards.

### 4. Battle-Tested Patterns
Each tool encodes proven prompt engineering patterns refined through real-world usage, not just theoretical best practices.

### 5. Structured Outputs
All tools produce well-structured outputs (markdown tables, JSON schemas) that are both human-readable and machine-parseable.

---

## Design Principles

### 1. Quality Over Quantity
Better to have 5 exceptional tools than 50 mediocre ones. Each tool should represent best-in-class prompt engineering.

### 2. Context Efficiency
Respect token limits. Gather only relevant context, filter aggressively, and provide concise but comprehensive information.

### 3. Consistency
All tools follow similar patterns for inputs, outputs, and error handling. Users should know what to expect.

### 4. Educational Errors
When something goes wrong, teach the user how to fix it. Every error is an opportunity to improve understanding.

### 5. Progressive Disclosure
Provide sensible defaults for quick usage, but allow power users to customize behavior through optional parameters.

---

## Comparison to Traditional MCP Servers

| Aspect | Traditional MCP Server | Rex |
|--------|----------------------|-----|
| **Primary Purpose** | Wrap external APIs | Provide expert prompts |
| **Data Source** | External services | Local codebase/git |
| **Value Proposition** | Access to external data | Expert-level analysis |
| **Extensibility** | Add API endpoints | Add prompt templates |
| **Output** | Raw API responses | Structured analytical reports |
| **Context Handling** | Pass through API data | Intelligent gathering & filtering |
| **Use Cases** | Data retrieval | Deep analysis & generation |

---

## Technical Considerations

### Token Management
- Monitor token usage in context gathering
- Implement smart truncation strategies
- Provide options for "concise" vs "detailed" outputs
- Warn when approaching limits

### Performance
- Cache git operations where possible
- Lazy-load file contents
- Implement timeouts for long operations
- Progress indicators for slow operations

### Security
- Never execute arbitrary code
- Respect .gitignore and user exclusions
- Sanitize file paths
- Rate limit expensive operations

### Compatibility
- Support major git workflows
- Handle monorepos gracefully
- Work with various project structures
- Compatible with all MCP clients

---

## Future Enhancements

### Short Term (3-6 months)
- Add 5-10 more core tools
- Implement caching layer for performance
- Create comprehensive test suite
- Build example integrations

### Medium Term (6-12 months)
- Support custom prompt templates (user-defined)
- Add prompt versioning and A/B testing
- Implement prompt analytics (which prompts work best)
- Create prompt marketplace/sharing

### Long Term (12+ months)
- ML-powered prompt optimization
- Cross-project learning (improve prompts based on usage)
- Integration with CI/CD pipelines
- Enterprise features (team templates, audit logs)

---

## Success Criteria

### Launch (v1.0)
- ✅ 2 core tools working flawlessly (code_review, dev_mode)
- ✅ Comprehensive documentation
- ✅ >80% test coverage
- ✅ Successfully integrates with Claude Desktop
- ✅ Clear installation and setup process

### Growth (v1.x)
- ✅ 10+ high-quality tools
- ✅ Active user community
- ✅ Regular tool additions
- ✅ Positive user feedback
- ✅ <500ms average response time

### Maturity (v2.0+)
- ✅ 25+ tools across all categories
- ✅ Custom prompt support
- ✅ Prompt marketplace
- ✅ Enterprise adoption
- ✅ Proven ROI (time saved, quality improved)

---

## Community & Contribution

### Contributing New Tools
1. Use `rex_dev_mode` to scaffold tool
2. Implement and test thoroughly
3. Write comprehensive documentation
4. Submit PR with examples
5. Community review and refinement

### Quality Bar for New Tools
- Must solve a real, common problem
- Prompt must be battle-tested (used in practice)
- Output must be structured and useful
- Documentation must include examples
- Tests must cover edge cases
- Error messages must be actionable

### Governance
- Open source (MIT License)
- Community-driven tool selection
- Core team maintains quality standards
- Regular releases (monthly)
- Transparent roadmap

---

## Conclusion

**Rex** represents a new category of MCP server - one that democratizes expert prompt engineering rather than just wrapping external APIs. By encoding battle-tested prompts as easily accessible tools, Rex helps LLMs perform sophisticated analytical and creative tasks with consistency and quality.

The combination of intelligent context gathering, structured outputs, and self-extensibility through developer mode makes Rex not just a tool, but a platform for building a library of expert-level prompts that improve over time.

---

## Next Steps

1. **Review this specification** - Ensure alignment with vision
2. **Refine tool designs** - Iterate on code_review and dev_mode specs
3. **Set up project** - Initialize repo with proper structure
4. **Implement foundation** - Build core utilities first
5. **Build first tool** - Complete rex_code_review as proof of concept
6. **Test thoroughly** - Validate with real repositories
7. **Add developer mode** - Enable self-extensibility
8. **Document everything** - Make it easy for others to contribute
9. **Launch and iterate** - Get feedback, improve, expand

---

**Document Version:** 1.0
**Last Updated:** 2025-10-25
**Status:** Draft Specification