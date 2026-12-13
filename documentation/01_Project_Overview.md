# 1. Project Overview

## Project
Multi-Tenant Distributed Workflow & Saga Orchestration Engine

## Assigned scope
Week 1 – Task 3: Build Express middleware for tenant context routing, rate-limiting, and cryptographic API key management.

## Introduction
A multi-tenant Software as a Service (SaaS) platform serves multiple organizations through a shared application. Each organization is a tenant. The platform must identify each tenant securely, restrict access to that tenant's resources, and prevent one tenant from consuming an unfair share of API capacity.

## Problem statement
Implement an Express.js middleware layer that authenticates API requests with secure API keys, derives trusted tenant context, and applies tenant-specific request limits.

## Objectives
- Authenticate client applications with API keys.
- Generate keys using cryptographically secure randomness.
- Store only keyed HMAC digests rather than raw keys.
- Support key expiration and revocation.
- Attach verified tenant identity to the request.
- Apply per-tenant rate limits with Redis-backed shared counters.
- Provide API documentation and repeatable test scenarios.

## Scope boundaries
This module provides the security and request-management foundation. It does not implement the React DAG editor, workflow definition validation, distributed Saga execution, retries, or compensation transactions.
