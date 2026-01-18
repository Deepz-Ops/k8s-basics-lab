# Task 2: Create a Deployment

## Scenario
Create a Deployment for a web application with multiple replicas and implement rolling updates.

## Requirements
- Create a Deployment with 3 replicas
- Use nginx or any web application image
- Implement rolling update strategy
- Perform a rolling update to a new version
- Rollback if needed

## Your Tasks
1. Create Deployment manifest
2. Deploy with 3 replicas
3. Update the image version
4. Observe rolling update behavior
5. Demonstrate rollback capability

## Deliverables
- `deployment.yaml` - Deployment manifest
- SOLUTION.md documenting the process

## Success Criteria
- 3 Pods running from the Deployment
- Zero downtime during updates
- Can rollback to previous version
- Proper labels and selectors configured
