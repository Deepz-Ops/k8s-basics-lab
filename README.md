# Kubernetes Practical Tasks

## 📋 Overview

This repository contains practical Kubernetes tasks designed to validate and strengthen K8s skills. These are **real-world assignments**, not tutorials—each task simulates actual work you'd encounter in production environments.

## 🎯 Purpose

- **Validate** that you have truly understood Kubernetes concepts
- **Test** your ability to solve real orchestration problems independently
- **Build** confidence in K8s workflows
- **Prepare** yourself for production-level Kubernetes work

## ✅ Prerequisites

Before attempting these tasks, you should have:
- Completed basic Kubernetes training
- Understanding of containers and Docker
- Access to a Kubernetes cluster (minikube, kind, or cloud provider)
- Familiarity with kubectl CLI
- Basic understanding of YAML

## 🗂️ Quick Navigation

**Beginner Tasks:**
- [Task 1: Deploy Your First Pod](task-01-first-pod/TASK.md)
- [Task 2: Create a Deployment](task-02-deployment/TASK.md)
- [Task 3: Expose with Services](task-03-services/TASK.md)
- [Task 4: ConfigMaps and Secrets](task-04-config-secrets/TASK.md)
- [Task 5: Persistent Storage](task-05-persistent-storage/TASK.md)

**Intermediate Tasks:**
- [Task 6: Multi-Container Pods](task-06-multi-container/TASK.md)
- [Task 7: StatefulSets](task-07-statefulsets/TASK.md)
- [Task 8: Ingress Configuration](task-08-ingress/TASK.md)
- [Task 9: Gateway API](task-09-gateway-api/TASK.md)
- [Task 10: Resource Management](task-10-resource-management/TASK.md)

**Advanced Tasks:**
- [Task 11: Health Checks](task-11-health-checks/TASK.md)
- [Task 12: RBAC and Security](task-12-rbac-security/TASK.md)
- [Task 13: Network Policies](task-13-network-policies/TASK.md)
- [Task 14: Horizontal Pod Autoscaling](task-14-hpa/TASK.md)
- [Task 15: Production Deployment](task-15-production/TASK.md)

---

## 📊 Evaluation Criteria

Each task will be evaluated on:

1. **Functionality** (40%): Does it work as specified?
2. **Best Practices** (20%): Following K8s best practices?
3. **Documentation** (20%): Can someone else understand and reproduce your work?
4. **Problem Solving** (10%): Did you handle edge cases?
5. **Efficiency** (10%): Optimized resource usage?

## 🎯 Submission Guidelines

For each task, submit:
1. All YAML manifests
2. SOLUTION.md with:
   - Your approach and architecture
   - Any assumptions made
   - Challenges faced and solutions
3. Screenshots or output demonstrating functionality

## 💡 Tips for Success

- **Read requirements carefully** - Missing requirements will result in task rejection
- **Test thoroughly** - Ensure everything works before submission
- **Document your work** - Explain your decisions
- **Use version control** - Commit your work regularly
- **Follow K8s best practices** - Labels, annotations, resource limits

## 🚫 Common Mistakes to Avoid

- Hardcoding values that should be in ConfigMaps/Secrets
- Not setting resource requests and limits
- Missing labels and selectors
- Ignoring security contexts
- Not testing failure scenarios
- Poor naming conventions

## 📚 Resources

- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [Gateway API Documentation](https://gateway-api.sigs.k8s.io/)

## 🤝 Getting Help

- Review Kubernetes documentation first
- Check K8s community forums and Stack Overflow
- Analyze error messages with `kubectl describe` and `kubectl logs`
- Test incrementally

---

**Good luck! These tasks will prepare you for real-world Kubernetes usage in production environments.**

🚢 **Remember: The goal is not just to complete the tasks, but to truly understand Kubernetes and be able to apply it confidently in production.**
