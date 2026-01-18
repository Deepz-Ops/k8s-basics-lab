# Task 11: Health Checks

## Scenario
Implement comprehensive health checks for application reliability.

## Requirements
- Configure liveness probes
- Configure readiness probes
- Configure startup probes
- Test probe failure scenarios
- Implement graceful shutdown

## Your Tasks
1. Add liveness probe to Deployment
2. Add readiness probe to Deployment
3. Add startup probe for slow-starting apps
4. Test probe failures
5. Configure proper probe timings

## Deliverables
- `deployment-with-probes.yaml`
- SOLUTION.md

## Success Criteria
- Liveness probe restarts unhealthy Pods
- Readiness probe removes Pods from Service
- Startup probe allows time for initialization
- No false positives during startup
