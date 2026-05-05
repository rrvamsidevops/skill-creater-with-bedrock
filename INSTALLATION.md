# Installation & Usage Guide

## Installation (5 minutes)

### Step 1: Download the Skill

Get the `bedrock-skill-creator.skill` file from your team.

### Step 2: Locate Your Claude Skills Folder

**macOS:**
```bash
mkdir -p ~/.claude/skills
```

**Windows:**
```
C:\Users\{YourUsername}\AppData\Local\Claude\skills
```

**Linux:**
```bash
mkdir -p ~/.claude/skills
```

### Step 3: Extract the Skill

```bash
# macOS/Linux
unzip bedrock-skill-creator.skill -d ~/.claude/skills/bedrock-skill-creator

# Windows
# Use Windows Explorer or PowerShell to extract to AppData\Local\Claude\skills\bedrock-skill-creator
```

### Step 4: Install Dependencies

```bash
# Install boto3 (AWS SDK)
pip install boto3
```

### Step 5: Configure AWS Credentials

#### Option A: Using AWS CLI (Recommended)
```bash
aws configure
# Follow prompts:
# AWS Access Key ID: [your-key]
# AWS Secret Access Key: [your-secret]
# Default region: us-east-1
# Default output format: json
```

#### Option B: Using Environment Variables
```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="us-east-1"
```

### Step 6: Restart Claude

Close and reopen Claude Desktop. The skill should now appear in your conversation.

## First Use

### Test the Skill

Open Claude and type:

```
Create a skill that does the following:
- Purpose: Extract key data from documents
- Audience: Data analysts
- Success criteria: Extract all relevant fields with 95% accuracy
```

Claude will:
1. Ask clarifying questions
2. Call Bedrock to generate a SKILL.md
3. Show you the skill preview
4. Let you test, refine, or download it

## Usage Examples

### Example 1: Simple Skill Creation

```
You: "I want a skill that summarizes long documents"

Claude: 
- Asks: Who will use this? What's success?
- Generates SKILL.md
- Shows preview
- Offers to test or refine
```

### Example 2: Test a Generated Skill

```
You: "Test the skill with this prompt: 
     'Summarize the impact of climate change on agriculture'"

Claude:
- Applies the skill
- Shows test results
- Asks if you want to refine further
```

### Example 3: Iterate and Improve

```
You: "The skill should also include recommendations"

Claude:
- Updates the skill
- Shows what changed
- Tests the improved version
- Ready to download/deploy
```

### Example 4: Download and Share

```
You: "I want to download this skill"

Claude:
- Provides download link
- Shows installation instructions
- You can share with team
```

## Commands & Shortcuts

### Quick Generate

Instead of answering questions, provide all details at once:

```
Create a skill with:
Use case: Extract invoice dates and amounts
Audience: Accounting team
Criteria: 100% accuracy on date parsing
Examples: See typical invoices at company.com/samples
```

### Quick Test

```
Test this skill with: "Extract date and amount from this sample invoice"
```

### Quick Refine

```
Update the skill to: Handle multiple currencies and date formats
```

### Download

```
Download this skill as a file
```

## File Structure After Installation

```
~/.claude/skills/bedrock-skill-creator/
├── SKILL.md                    ← Main skill definition
├── scripts/
│   └── bedrock_helper.py       ← Helper script (optional, for CLI use)
├── references/
│   ├── bedrock-setup.md        ← AWS setup guide
│   └── examples.md             ← Example skills
└── assets/
    └── README.md               ← Documentation
```

## Troubleshooting

### "Skill not appearing in Claude"

1. Check folder location:
   - macOS: `~/.claude/skills/bedrock-skill-creator/`
   - Windows: `C:\Users\{You}\AppData\Local\Claude\skills\bedrock-skill-creator\`

2. Restart Claude completely (close and reopen)

3. Check SKILL.md exists in the folder

### "AWS Error: Invalid credentials"

```bash
# Verify credentials are set
aws sts get-caller-identity

# If error, reconfigure
aws configure
```

### "Model not available"

1. Go to [AWS Bedrock Console](https://console.aws.amazon.com/bedrock/)
2. Click "Model access"
3. Request access to "Claude 3.5 Sonnet"
4. Wait for approval (usually instant)

### "Timeout errors"

- This is normal, Bedrock API can be slow
- Try again, usually works on retry
- Check your internet connection

### "boto3 not found"

```bash
pip install boto3 --upgrade
```

### "Permission denied"

**macOS/Linux:**
```bash
chmod -R 755 ~/.claude/skills/bedrock-skill-creator/
```

**Windows:**
- Right-click folder → Properties → Security
- Ensure your user has Read & Execute permissions

## Advanced Usage

### Using the Script Directly

For advanced users, you can call the helper script directly:

```bash
# Generate a skill
python ~/.claude/skills/bedrock-skill-creator/scripts/bedrock_helper.py generate \
  --usecase "Extract data from PDFs" \
  --audience "Data engineers" \
  --criteria "95% accuracy"

# Test a skill
python ~/.claude/skills/bedrock-skill-creator/scripts/bedrock_helper.py test \
  --skill-file my-skill.md \
  --prompt "Test with sample invoice"

# Refine a skill
python ~/.claude/skills/bedrock-skill-creator/scripts/bedrock_helper.py refine \
  --skill-file my-skill.md \
  --feedback "Add multi-page support"
```

### Batch Generate Skills

Create multiple skills programmatically:

```bash
#!/bin/bash
python bedrock_helper.py generate --usecase "Extract PDFs" --audience "Data team" --criteria "95%"
python bedrock_helper.py generate --usecase "Review code" --audience "Developers" --criteria "Accurate"
python bedrock_helper.py generate --usecase "Summarize text" --audience "Analysts" --criteria "Concise"
```

## Sharing Skills with Team

Once you create a skill:

1. Download the SKILL.md file
2. Create a new skill folder: `~/.claude/skills/my-skill/`
3. Place the SKILL.md file inside
4. Share the folder with your team
5. They place it in their `~/.claude/skills/` folder
6. They restart Claude

OR:

1. Share the .skill file directly
2. They extract it to `~/.claude/skills/`

## Team Collaboration

### Setting Up a Skill Repository

Create a shared folder for your team's skills:

```bash
# Company shares this folder with team
/company-skills/
├── pdf-extractor/
│   └── SKILL.md
├── code-reviewer/
│   └── SKILL.md
├── research-helper/
│   └── SKILL.md
└── README.md  # Instructions
```

Team members:
```bash
cp -r /company-skills/* ~/.claude/skills/
```

## Best Practices

1. **Test thoroughly** before sharing with team
2. **Document limitations** in the skill description
3. **Version your skills** (add version number to name if updating)
4. **Get feedback** from users
5. **Iterate** based on feedback
6. **Archive old versions** when updating

## FAQ

**Q: Can I use this without AWS Bedrock?**
A: No, this skill specifically uses Bedrock for generation. If you want to use Claude API instead, let us know.

**Q: What are the costs?**
A: AWS Bedrock charges per token used. Generating a skill typically costs <$0.01. See [AWS pricing](https://aws.amazon.com/bedrock/pricing/).

**Q: Can I modify the skill creator itself?**
A: Yes! The SKILL.md and scripts are in the extracted folder. Modify as needed.

**Q: How do I update to a new version?**
A: Download the latest .skill file and repeat the installation steps, or manually update SKILL.md.

**Q: Does this work offline?**
A: No, it requires AWS Bedrock API access.

## Next Steps

1. ✅ Install the skill
2. 🚀 Create your first skill
3. 🧪 Test with real use cases
4. 💾 Share with your team
5. 🔄 Iterate and improve based on feedback

## Support

- Check [references/bedrock-setup.md](./references/bedrock-setup.md) for AWS setup
- See [references/examples.md](./references/examples.md) for example skills
- Ask Claude directly: "How do I create a skill for X?"

Happy skill building! 🎉
