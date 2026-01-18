# Task 10: Resource Management

## Scenario
Implement resource requests, limits, and Quality of Service (QoS) classes.

## Requirements
- Set CPU and memory requests
- Set CPU and memory limits
- Create Pods with different QoS classes (Guaranteed, Burstable, BestEffort)
- Implement ResourceQuota for namespace
- Implement LimitRange

## Your Tasks
1. Create Pods with resource specifications
2. Demonstrate all 3 QoS classes
3. Create ResourceQuota
4. Create LimitRange
5. Test resource enforcement

## Deliverables
- `pod-guaranteed.yaml`
- `pod-burstable.yaml`
- `pod-besteffort.yaml`
- `resourcequota.yaml`
- `limitrange.yaml`
- SOLUTION.md

## Success Criteria
- Pods assigned correct QoS classes
- ResourceQuota enforced
- LimitRange applied to new Pods
- Resource limits respected
