# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

StarCasualty CRM — a web-based CRM for StarCasualty auto insurance marketing professionals to manage agency relationships. Users capture structured visit notes, track follow-ups, and analyze feedback trends across their agent network.

## Specification

The product spec lives in `mockup_spec.md`. Key screens:
- **Dashboard**: Agency search, upcoming visits, recent notes, pending actions
- **Agency Profile**: Agency info, visit history table, add-visit entry point
- **Visit Notes Form**: Structured feedback (System/Portal, Underwriting, Claims, Other), optional premium comparison, follow-up actions with priority, tags
- **Reports/Analytics**: Filterable charts (bar: feedback counts, line: follow-up trends), highlighted urgent/overdue items
- **Mobile/Tablet**: Simplified scrollable form, auto-save, swipe-to-complete

## Project Status

Greenfield project. Currently spec-only — no build system, framework, or source code established yet.

## Related Projects

Part of the StarCasualty ecosystem at `/Users/arunesh/StarCasualty/`:
- `inaza_integ/` — ColdFusion API integration for ISi insurance platform
- `starbot/` — Streamlit Python app for document automation
- `starpop_sync/` — Python database sync tool
