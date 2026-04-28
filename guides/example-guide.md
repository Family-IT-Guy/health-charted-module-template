# Example Guide

This is a placeholder guide. Replace it with your module's actual guide(s) or remove it if your module doesn't need on-demand guides.

## When to read this guide

Describe the trigger condition. The session-init module scan reads MODULE.json's `guides[].trigger` field to know when to surface this guide.

## Structure

Guides describe reasoning patterns, not facts. Use them to instruct the LLM how to think about a domain concern when the trigger fires.

Examples of good guide content:

- "When the user asks about [domain topic], walk through these steps..."
- "When evaluating [domain claim], check these axes..."
- "When user data shows [pattern], surface [specific connection]..."

Avoid:

- Stating empirical facts (those go in wiki/research)
- Static reference data (that goes in reference/)
- Behavioral rules (those live in HC core only)
