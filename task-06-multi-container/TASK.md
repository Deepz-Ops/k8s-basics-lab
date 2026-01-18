# Task 6: Multi-Container Pods

## Scenario
Deploy a Pod with multiple containers using sidecar and init container patterns.

## Requirements
- Create Pod with main application container
- Add sidecar container for logging
- Add init container for setup tasks
- Containers share volume for log files
- Init container must complete before main starts

## Your Tasks
1. Create multi-container Pod manifest
2. Implement sidecar pattern
3. Implement init container
4. Configure shared volumes
5. Verify container startup order

## Deliverables
- `multi-container-pod.yaml`
- SOLUTION.md

## Success Criteria
- Init container completes successfully
- Main and sidecar containers running
- Shared volume accessible to both containers
- Proper container startup sequence
