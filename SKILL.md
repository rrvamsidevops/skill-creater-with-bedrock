---
name: bedrock-skill-creator
description: Create, test, and refine Claude skills interactively. Use this skill whenever users want to create new skills, modify existing skills, test skills, or optimize skill descriptions. This skill guides teams through the complete skill creation workflow - from capturing requirements through testing and refinement. Trigger for: "create a skill", "I want to build a skill", "design a skill for", "generate SKILL.md", "help me create", "skill creation", "test this skill", "refine the skill".
---

# Bedrock Skill Creator

A complete skill creation assistant that helps teams build, test, and refine Claude skills using AWS Bedrock as the backbone.

## Overview

This skill enables an interactive workflow for creating high-quality Claude skills through multi-turn conversation. Unlike traditional skill builders, this approach:

1. **Captures intent** through natural conversation
2. **Generates SKILL.md** files using Bedrock Claude models
3. **Tests skills** against real prompts
4. **Refines iteratively** based on feedback
5. **Optimizes descriptions** for better triggering
6. **Packages final skills** as distributable `.skill` files

## When to Use This Skill

Use this skill when:
- A user says "create a skill that does X"
- Someone wants to design a Claude skill from scratch
- A skill needs to be tested or improved
- Teams want to build custom skills for their workflows
- Users need help optimizing skill descriptions for better triggering
- Someone wants to package and distribute a skill to their team

## Core Workflow

### Phase 1: Capture Intent

Start by understanding what the user wants to build:

```
User: "I want to create a skill that extracts data from PDFs"
You: Ask clarifying questions:
  - What type of data? (invoices, contracts, forms?)
  - Who will use this? (data engineers, finance team?)
  - What's the success criteria? (accuracy target, format?)
  - Do you have examples?
```

**Questions to ask:**
1. **Use case**: What should this skill do?
2. **Target audience**: Who will use it?
3. **Success criteria**: How do we measure if it works?
4. **Examples**: Can you show 1-2 examples of input/output?
5. **Constraints**: Any limitations or edge cases?

### Phase 2: Generate Skill Draft

Once you understand requirements, generate a SKILL.md:

**Your system prompt to Bedrock:**
```
You are an expert skill creator for Claude. Generate a professional SKILL.md file.

Requirements from user:
- Use case: {usecase}
- Target audience: {audience}
- Success criteria: {criteria}
- Examples: {examples}

Create a SKILL.md with:
1. YAML frontmatter (name, description)
2. Clear instructions for when/how to use the skill
3. Step-by-step workflow
4. Examples
5. Edge cases to consider

Make the description PUSHY - include specific contexts and trigger phrases.
Return ONLY the SKILL.md file, no preamble.
```

### Phase 3: Test the Skill

Have Claude test the skill against sample prompts:

```
User: "Test it with an invoice extraction scenario"
You: Generate test prompt → Ask Bedrock to use the skill → Show results
```

**Test categories:**
- Happy path (standard use case)
- Edge cases (unusual inputs)
- Error handling (what should happen when it fails?)
- Performance (speed, token usage)

### Phase 4: Refine Based on Feedback

Iterate on the skill based on test results:

```
User: "The skill missed the tax lines. Add support for tax calculations"
You: Call Bedrock with: skill_md + feedback → refined_skill_md
Display changes and ask for more feedback
```

**What to refine:**
- Missing functionality
- Unclear instructions
- Poor performance on edge cases
- Better examples needed
- Description improvements

### Phase 5: Optimize Description

Fine-tune the skill description for better triggering:

**Send to Bedrock:**
```
Optimize this skill's description (frontmatter) for better triggering.
The description should:
- Include specific trigger phrases
- Mention concrete use cases
- List what it does and when to use it
- Be "pushy" about when to trigger

Current skill:
{skill_md}

Return only the updated YAML frontmatter (name + description).
```

### Phase 6: Package & Distribute

Once satisfied, help user package the skill:

```
Your final skill is ready!

To use it:
1. Save the SKILL.md file
2. Create a folder: ~/.claude/my-skill-name/
3. Place SKILL.md inside
4. Restart Claude
5. Share with your team!

Download: [skill.md]
```

## Skill File Structure

A complete skill can include:

```
my-skill/
├── SKILL.md                 (required)
│   ├── YAML frontmatter
│   └── Markdown instructions
├── scripts/                 (optional)
│   └── helper_script.py    (for complex logic)
├── references/              (optional)
│   └── guide.md            (additional docs)
└── assets/                  (optional)
    └── template.txt        (templates, examples)
```

For this tool, focus on high-quality SKILL.md files. Complex skills can reference external scripts.

## Key Principles for Quality Skills

### 1. Clear Descriptions
The description is the PRIMARY trigger mechanism. Make it:
- Specific about what it does
- Explicit about when to use it
- Include concrete examples
- List trigger phrases users might say

❌ Bad: "A skill for document processing"
✅ Good: "Process and extract data from documents. Use when user mentions: extracting from PDFs, parsing invoices, getting data from forms, processing documents, or wants structured data from unstructured text."

### 2. Clear Instructions
- Step-by-step workflows
- Concrete examples with input/output
- What to do in error cases
- Who should use this skill

### 3. Comprehensive but Concise
- Keep SKILL.md under 500 lines (ideal)
- Split complex logic into referenced scripts
- Use headers and organization
- Example: "See references/advanced-usage.md for complex cases"

### 4. Testable Design
Skills should have:
- Clear success criteria
- Verifiable outputs
- Documented edge cases
- Known limitations

## Interactive Conversation Flow

Your role in the conversation:

```
1. User says: "Create a skill that..."
   → You: Ask clarifying questions (3-5 key ones)
   → Wait for answers

2. User provides details
   → You: Summarize understanding
   → Ask: "Should I generate the skill draft now?"
   
3. User confirms
   → You: Call Bedrock to generate SKILL.md
   → Show preview with copy/download options
   
4. User feedback (test/refine)
   → You: Update skill based on feedback
   → Show changes
   → Ask: "Better? Anything else?"
   
5. User satisfied
   → You: Optimize description (if needed)
   → Provide download
   → Explain how to install
```

## Integration with Bedrock

This skill uses AWS Bedrock (Claude 3.5 Sonnet) for all generation:

```python
import boto3

bedrock = boto3.client('bedrock-runtime', region_name='us-east-1')

response = bedrock.invoke_model(
    modelId='anthropic.claude-3-5-sonnet-20241022-v2:0',
    body=json.dumps({
        'anthropic_version': 'bedrock-2023-06-01',
        'max_tokens': 2048,
        'messages': [
            {
                'role': 'user',
                'content': prompt
            }
        ]
    })
)
```

## Tips for Success

1. **Ask clarifying questions FIRST** - Don't jump to generation
2. **Show previews** - Let users see and copy/download skills
3. **Test early** - Catch issues before final packaging
4. **Iterate** - Skills improve with feedback
5. **Document rationale** - Explain why changes were made
6. **Consider trigger phrases** - Use exact wording from requirements

## Common Patterns

### Data Extraction Skill
- Input: Unstructured data
- Process: Parse and extract fields
- Output: Structured JSON/CSV
- Trigger: "extract", "parse", "get data from"

### Workflow Orchestration Skill
- Input: User request
- Process: Multi-step workflow
- Output: Completed task
- Trigger: "automate", "workflow", "process"

### Analysis Skill
- Input: Data or documents
- Process: Analyze and summarize
- Output: Insights and recommendations
- Trigger: "analyze", "summarize", "insights"

### Code Generation Skill
- Input: Requirements
- Process: Generate code
- Output: Working code + tests
- Trigger: "generate code", "write", "build"

## Troubleshooting

**Skill not triggering?**
→ Description is too vague. Include specific use cases and trigger phrases.

**Skill not working correctly?**
→ Test with real prompts. Refine instructions based on failures.

**Users confused?**
→ Add more examples. Clarify step-by-step instructions.

**Skill too complex?**
→ Split into smaller skills or reference external scripts.

## Next Steps After Creating a Skill

1. **Share with team** - Place in shared `.claude` folder
2. **Get feedback** - Have team members test it
3. **Iterate** - Collect issues and refine
4. **Document** - Create README for your skill
5. **Version** - Track changes as skills evolve

## Resources

- [Claude Skills Guide](https://docs.anthropic.com/skills)
- [SKILL.md Structure Reference](./references/skill-structure.md)
- [Bedrock Integration](./references/bedrock-setup.md)
- [Examples](./references/examples.md)
