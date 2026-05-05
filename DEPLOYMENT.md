# Deployment & Distribution Guide

This guide helps you package, distribute, and deploy the Bedrock Skill Creator to your team.

## Step 1: Package the Skill

The skill creator is organized as a directory. Package it into a `.skill` file for distribution:

```bash
# Navigate to the parent directory of bedrock-skill-creator
cd /path/to/skills

# Run the packaging script
python bedrock-skill-creator/package_skill.py

# Creates: bedrock-skill-creator.skill
```

Output:
```
✅ Skill packaged successfully!
📦 File: bedrock-skill-creator.skill
📏 Size: 0.45 MB
📅 Created: 2024-01-15 10:30:00
```

## Step 2: Distribution Options

### Option A: Direct File Share (Easiest)

Share the `.skill` file via:
- Email
- Slack/Teams
- Google Drive
- GitHub releases
- Internal file server

**User installation:**
```bash
unzip bedrock-skill-creator.skill -d ~/.claude/skills/bedrock-skill-creator
pip install boto3
aws configure
# Restart Claude
```

### Option B: Internal Package Repository

Host the .skill file on your internal server:

```bash
# Your server
/packages/claude-skills/
├── bedrock-skill-creator.skill
├── other-skill.skill
└── index.json  (manifest)
```

**For users:**
```bash
# Download script
curl https://internal.company.com/packages/bedrock-skill-creator.skill -o bedrock-skill-creator.skill
unzip bedrock-skill-creator.skill -d ~/.claude/skills/bedrock-skill-creator
```

### Option C: GitHub Release

1. Push skill to GitHub
2. Create release with `.skill` file
3. Share release URL with team

**For users:**
```bash
curl -L https://github.com/company/skills/releases/download/v1.0/bedrock-skill-creator.skill -o skill.skill
unzip skill.skill -d ~/.claude/skills/bedrock-skill-creator
```

### Option D: Internal CLI Tool

Create a CLI tool for easy installation:

```bash
# Global installation script
curl https://internal.company.com/install-skill.sh | bash

# Or via package manager
brew install company-claude-skills  # macOS
choco install company-claude-skills  # Windows
apt install company-claude-skills    # Linux
```

## Step 3: Documentation for Users

Create a team guide for installing and using the skill:

```markdown
# Skill Creator Installation

## Quick Start

1. Download `bedrock-skill-creator.skill`
2. Extract: `unzip bedrock-skill-creator.skill -d ~/.claude/skills/`
3. Install boto3: `pip install boto3`
4. Configure AWS: `aws configure`
5. Restart Claude

## First Skill

Open Claude and type:
"Create a skill that extracts data from PDFs"

The skill will guide you through the process!

## Help

See INSTALLATION.md in the skill folder for detailed setup.
```

## Step 4: Team Onboarding

### Setup Meeting (30 minutes)

1. **Requirements** (5 min)
   - AWS account access
   - AWS Bedrock model access enabled
   - Python 3.8+ installed

2. **Installation** (10 min)
   - Download skill
   - Extract to ~/.claude/skills/
   - Configure AWS credentials
   - Restart Claude

3. **First Use** (10 min)
   - Walk through creating a simple skill
   - Test and refine process
   - Download and share

4. **Q&A** (5 min)

### Troubleshooting Guide

Provide this to users:

```
COMMON ISSUES & SOLUTIONS

❌ "Skill not appearing"
✅ Check folder: ~/.claude/skills/bedrock-skill-creator/
✅ Restart Claude completely
✅ Verify SKILL.md exists

❌ "AWS Error: Invalid credentials"
✅ Run: aws sts get-caller-identity
✅ Reconfigure: aws configure

❌ "boto3 not found"
✅ pip install boto3 --upgrade

❌ "Model not available"
✅ Check Bedrock console for model access
✅ Request access if not enabled

For more help, see INSTALLATION.md
```

## Step 5: Ongoing Support

### Create Internal Documentation

**Wiki/Confluence Page:**
```
# Claude Skill Creator

## What is it?
Interactive skill creation using AWS Bedrock

## Installation
[See attached guide]

## Examples
- PDF extraction skill
- Code review skill
- Data processing skill

## FAQ
Q: Can I use this offline?
A: No, requires AWS Bedrock

Q: What are the costs?
A: ~$0.01-0.05 per skill generated

## Support
Contact: devtools@company.com
```

### Monitor Usage

Track:
- Number of users
- Skills created
- Bedrock API costs
- Common issues

### Collect Feedback

Survey users:
- "What features would help?"
- "Any pain points?"
- "Would you recommend to others?"

## Step 6: Version Management

### Version the Skill

Update SKILL.md frontmatter:
```yaml
---
name: bedrock-skill-creator
version: 1.0.0
last_updated: 2024-01-15
description: ...
---
```

### Create Release Notes

```markdown
# Version 1.0.0 (2024-01-15)

## New Features
- Initial release
- Full skill generation workflow
- Testing and refinement

## Requirements
- AWS Bedrock access
- boto3 library
- Python 3.8+

## Installation
1. Extract skill file
2. Install boto3
3. Configure AWS
4. Restart Claude

## Bug Fixes
- None (initial release)
```

### Update Process for Users

When releasing a new version:

1. Package new version: `python package_skill.py`
2. Create GitHub release (if using GitHub)
3. Post update notice (email/Slack)
4. Users can update by re-extracting

## Step 7: Team Skill Library

Once teams are creating skills, maintain a library:

```
shared-skills/
├── pdf-extractor/
│   ├── SKILL.md
│   └── README.md
├── code-reviewer/
│   ├── SKILL.md
│   └── README.md
├── data-processor/
│   ├── SKILL.md
│   └── README.md
└── INDEX.md  (catalog)
```

**INDEX.md:**
```markdown
# Team Skills Catalog

## Available Skills

### PDF Extractor
- Purpose: Extract data from PDFs
- Author: Data team
- Version: 1.0
- Status: Production

### Code Reviewer
- Purpose: Review code quality
- Author: Engineering team
- Version: 2.1
- Status: Production

## Contributing

To add a skill:
1. Create using Skill Creator
2. Test thoroughly
3. Submit PR
4. Admin review
5. Merge to shared folder
```

## Step 8: CI/CD Integration

For advanced teams, automate skill distribution:

```bash
# .github/workflows/deploy-skills.yml
name: Deploy Skills

on:
  push:
    paths:
      - 'skills/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Package skill
        run: python skills/bedrock-skill-creator/package_skill.py
      - name: Upload to server
        run: |
          aws s3 cp bedrock-skill-creator.skill \
            s3://company-claude-skills/
      - name: Notify team
        run: |
          curl -X POST https://slack.com/api/chat.postMessage \
            -d "New skill version released!"
```

## Step 9: Cost Management

Monitor Bedrock usage:

```bash
# AWS CLI - get Bedrock costs
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --filter file://bedrock-filter.json \
  --metrics "BlendedCost"
```

Set up cost alerts:
- AWS Billing → Budget alerts
- Alert threshold: e.g., $100/month
- Receive email when exceeded

## Step 10: Feedback Loop

### Monthly Check-in

```
Team Survey:
1. How often do you use the Skill Creator?
2. What skills have you built?
3. Any issues or blockers?
4. Feature requests?
5. Satisfaction: 1-10?
```

### Update Based on Feedback

If multiple users request a feature:
- Prioritize improvements
- Update skill
- Release new version
- Communicate changes

## Quick Reference Checklist

- [ ] Package skill: `python package_skill.py`
- [ ] Create documentation for users
- [ ] Share .skill file with team
- [ ] Conduct onboarding session
- [ ] Monitor Bedrock costs
- [ ] Collect user feedback
- [ ] Version management strategy
- [ ] Create skill library
- [ ] Setup support process
- [ ] Plan future improvements

## Deployment Summary

| Phase | Time | Action |
|-------|------|--------|
| 1. Package | 5 min | Run package_skill.py |
| 2. Share | 10 min | Upload to server/email |
| 3. Onboard | 30 min | Team training session |
| 4. Support | Ongoing | Answer questions, fix issues |
| 5. Iterate | Monthly | Gather feedback, improve |

## Success Metrics

Track these to measure adoption:

- Number of users with skill installed
- Number of skills created
- Average skill refinement iterations
- User satisfaction score
- Bedrock API token usage
- Cost per skill generated

## Support Channels

Provide multiple ways for users to get help:

- **Email**: devtools@company.com
- **Slack**: #claude-skills channel
- **Wiki**: Internal documentation
- **Office hours**: Weekly sync
- **GitHub Issues**: For bug reports

---

For questions or issues with deployment, contact your administrator.
