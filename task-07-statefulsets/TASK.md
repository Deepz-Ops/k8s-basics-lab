# Task 7: StatefulSets

## Scenario
Deploy a stateful application (database) using StatefulSet.

## Requirements
- Create StatefulSet for MongoDB/PostgreSQL
- Configure persistent storage per Pod
- Implement stable network identities
- Scale StatefulSet up and down
- Verify ordered Pod creation/deletion

## Your Tasks
1. Create StatefulSet manifest
2. Configure volumeClaimTemplates
3. Create headless Service
4. Scale StatefulSet
5. Verify stable Pod names and storage

## Deliverables
- `statefulset.yaml`
- `headless-service.yaml`
- SOLUTION.md

## Success Criteria
- Pods have stable, predictable names
- Each Pod has its own PVC
- Ordered Pod creation and deletion
- Headless Service for stable DNS
