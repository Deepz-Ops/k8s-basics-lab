# Task 14: Horizontal Pod Autoscaling

## Scenario
Implement auto-scaling based on CPU and memory metrics.

## Requirements
- Install Metrics Server
- Create HorizontalPodAutoscaler (HPA)
- Configure CPU-based scaling
- Configure memory-based scaling (optional)
- Generate load to trigger scaling
- Observe scale-up and scale-down

## Your Tasks
1. Install Metrics Server
2. Create Deployment with resource requests
3. Create HPA
4. Generate load
5. Monitor scaling behavior

## Deliverables
- `deployment.yaml` (with resources)
- `hpa.yaml`
- SOLUTION.md

## Success Criteria
- Metrics Server running
- HPA scales Pods based on CPU
- Scale-up occurs under load
- Scale-down occurs when load decreases
- Min/max replicas respected
