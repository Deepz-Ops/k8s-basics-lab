# Task 13: Network Policies

## Scenario
Implement network segmentation using NetworkPolicies.

## Requirements
- Create default deny-all policy
- Create policy allowing specific Pod-to-Pod communication
- Create policy for ingress traffic
- Create policy for egress traffic
- Test network isolation

## Your Tasks
1. Create deny-all NetworkPolicy
2. Create allow-specific NetworkPolicy
3. Test Pod-to-Pod communication
4. Verify blocked traffic
5. Document network segmentation

## Deliverables
- `networkpolicy-deny-all.yaml`
- `networkpolicy-allow.yaml`
- SOLUTION.md

## Success Criteria
- Default deny policy blocks all traffic
- Allow policy permits specific communication
- Unauthorized Pods cannot communicate
- Network segmentation enforced
