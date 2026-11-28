# NMS_Tools PythonTools Integration

**Part of:** NMS_Tools

**Document:** PythonTools Integration Reference

**Author:** Leon McClatchey, Linktech Engineering LLC

**License:** MIT

**Requires:** NMS_Tools, PythonTools

**Last Updated:** 2026-11-27

---

## Table of Contents

1. Overview
2. Purpose
3. Components Used
4. Logging Integration
5. Execution Services
6. Responsibility Boundaries
7. Future Use
8. Summary
9. Notes

---

## 1. Overview

NMS_Tools uses PythonTools as a shared utility and execution library.

PythonTools provides reusable functionality that allows NMS_Tools to avoid duplicating common implementations for command execution, logging, SSH connectivity, secret management, and system interaction.

NMS_Tools consumes PythonTools services but remains fully responsible for monitoring logic, result interpretation, Nagios output generation, and tool-specific behavior.

---

## 2. Purpose

The purpose of this document is to describe how NMS_Tools integrates with PythonTools.

The goals of the integration are to:

* Reuse common execution functionality.
* Maintain consistent logging behavior.
* Reduce duplicated code.
* Improve maintainability.
* Standardize execution behavior across tools.

PythonTools acts as an upstream dependency and execution utility for NMS_Tools.

---

## 3. Components Used

NMS_Tools currently uses various PythonTools capabilities including:

* Logging integration
* Command execution helpers
* SSH connectivity
* Secret handling
* Utility functions

Specific component usage may vary between individual NMS_Tools utilities.

---

## 4. Logging Integration

NMS_Tools follows the standard Linktech Engineering logging model.

PythonTools receives an injected logger from NMS_Tools.

NMS_Tools defines:

* Log file locations
* Log formatting
* Log retention
* Redaction policies

PythonTools provides logging hooks but does not define logging policy.

If no logger is available, PythonTools uses its NullLogger implementation.

---

## 5. Execution Services

PythonTools may be used by NMS_Tools utilities for:

* Local command execution
* Privileged command execution
* Remote command execution
* SSH session management

PythonTools returns structured execution results.

NMS_Tools consumes those results and generates monitoring-specific output.

Examples include:

* Nagios status generation
* Service monitoring
* Certificate monitoring
* Interface monitoring
* Future monitoring tools

PythonTools executes commands.

NMS_Tools interprets monitoring results.

---

## 6. Responsibility Boundaries

Responsibilities are intentionally separated.

PythonTools responsibilities:

* Execute commands
* Manage sessions
* Provide logging hooks
* Handle authentication integration
* Return structured results

NMS_Tools responsibilities:

* Collect monitoring data
* Apply monitoring thresholds
* Generate Nagios output
* Interpret execution results
* Determine monitoring state

This separation improves reusability and maintainability.

---

## 7. Future Use

Future NMS_Tools components may consume additional PythonTools functionality.

Potential areas include:

* Network helpers
* File-system helpers
* Operating-system helpers
* Connection testing
* Utility functions

As PythonTools evolves, NMS_Tools may adopt additional shared services where appropriate.

---

## 8. Summary

PythonTools provides shared execution and utility services for NMS_Tools.

Key benefits include:

* Code reuse
* Consistent execution behavior
* Shared logging integration
* Centralized SSH functionality
* Reduced maintenance overhead

NMS_Tools remains responsible for all monitoring, classification, threshold, and reporting behavior.

---

## 9. Notes

This document focuses exclusively on PythonTools usage within NMS_Tools.

For related information, see:

* [index.md](index.md)
* [Installation.md](Installation.md)
* [Logging.md](Logging.md)
* [Monitoring.md](Monitoring.md)
* [Roadmap.md](Roadmap.md)
* [suite_layout.md](suite_layout.md)
* [FLAGS.md](FLAGS.md)

Authoritative PythonTools documentation belongs within the PythonTools project itself.