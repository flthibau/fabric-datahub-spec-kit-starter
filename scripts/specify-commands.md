# Useful Commands (Spec Kit)

## Standard Phases

```bash
# Initialize Spec Kit in current directory
specify init . --ai copilot --force

# Check installed tools
specify check
```

## Slash Commands (in VS Code with Copilot)

```bash
# Core workflow
/speckit.constitution   # Review and update project principles
/speckit.specify        # Define what you want to build
/speckit.clarify        # Clarify underspecified areas
/speckit.plan           # Create technical implementation plan
/speckit.tasks          # Generate actionable task list
/speckit.implement      # Execute implementation

# Optional quality checks
/speckit.analyze        # Cross-artifact consistency check
/speckit.checklist      # Generate quality checklist
```

## Generate Implementation Tasks for FET

```bash
# After planning, generate tasks for Extensibility Toolkit
/speckit.tasks Focus on creating Fabric workload items using FET

# Then implement
/speckit.implement
```

## Environment Variables

```bash
# Override feature detection for non-Git repos
export SPECIFY_FEATURE="001-data-product-item"
```
