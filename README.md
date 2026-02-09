# LFX Mentorship 2026 Pre-Test Submission

**Project**: Cloud-Edge Simulation Benchmark for LLM Speculative Decoding  
**Issue**: kubeedge/ianvs#304  

## Overview

This repository contains my pre-test submission for the LFX Mentorship program.

## Contents

- **RUNLOG.md** - Complete execution log with all commands, errors and solutions
- **issues.md** -  bug report with 4 issues

## Key Findings

Found and fixed 4 bugs that block new users:

1. **Missing `sedna` dependency** - core framework not installed automatically
2. **Missing `colorlog` dependency** in core `requirements.txt`
3. **Missing `retry` dependency** in example `requirements.txt`  
4. **Dead code import `LadeSpecDecLLM`** causing ImportError

All bugs documented with reproduction steps, error outputs and a pr fixing the same.

## System Environment

- **OS**: Ubuntu 24.04.3 LTS
- **Python**: 3.12.3
- **GPU**: NVIDIA RTX 4050 (6GB)
- **CUDA**: 13.0

## Links

- GitHub Issue: https://github.com/kubeedge/ianvs/issues/333
- Pull Request: 