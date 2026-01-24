# OctoAcme — Release & Deployment Guide

## Purpose
Standardize how OctoAcme releases features to production to reduce risk and improve observability.

## Release Types
- Patch: hotfixes addressing critical production issues
- Minor: incremental features and improvements
- Major: significant functionality or breaking changes

## Pre-release requirements
- All acceptance criteria met and PRs merged
- Passing CI and security scans
- Release notes drafted
- Rollback / mitigation plan documented (reviewed by DevOps Engineer)
- Smoke tests prepared
- Infrastructure and deployment readiness confirmed by DevOps Engineer

## Deployment Checklist
- [ ] Deployment window scheduled (if needed) — coordinate with DevOps Engineer
- [ ] Backup or snapshot (if applicable) — verified by DevOps Engineer
- [ ] Deploy to staging and run smoke tests
- [ ] Deploy to production (automated pipeline preferred) — executed by DevOps Engineer or via automated CI/CD
- [ ] Run post-deploy verifications — monitoring confirmed by DevOps Engineer
- [ ] Announce release to stakeholders and support

## Rollback & Incident Playbook
- If a deployment fails or causes a critical issue:
  - Trigger incident response and notify on-call (DevOps Engineer leads response)
  - Rollback to last known-good release if necessary (executed by DevOps Engineer)
  - Triage root cause and capture action items (DevOps Engineer facilitates post-incident review)

## Release Notes Template
- Release name / number:
- Date:
- Summary:
- Notable changes:
- Migration steps (if any):
- Known issues:
