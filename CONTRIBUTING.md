# Contributing

Community contributions welcome!

## What to Contribute
- New workflows for OCI services not yet covered
- Profile enhancements with better model selection guidance
- Code examples in `workflows/` that are verified to work
- Pricing updates (always include verification date and source URL)

## Workflow File Standards
- Use the existing workflow files as templates
- Include: Purpose, Prerequisites, Steps, Quality Gates
- Code examples must be tested against OCI
- Pricing: ALWAYS include source URL and verification date
- Model IDs: NEVER hardcode — always include a verify comment

## Naming Conventions
- Workflow files: `NN-descriptive-name.md` (numbered for ordering)
- Profile files: `domain-name.md`
- Instruction files: `topic-name.md`

## Model ID Policy
When including model IDs in code examples:
```python
# ALWAYS add this comment next to any model ID:
MODEL_ID = "cohere.command-a-03-2025"  # Verify at: docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm
```

## Pull Request Process
1. Fork the repo
2. Create a feature branch
3. Test your workflow against a real OCI tenancy if possible
4. Submit PR with description of what was tested

## Trademark Reminder
This is an unofficial community project. Do not include Oracle logos or imply official Oracle endorsement.
