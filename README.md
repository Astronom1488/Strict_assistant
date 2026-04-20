# Strict Assistant

## Overview
Strict Assistant is a decision-support API built with FastAPI and an LLM integration layer.

Unlike a standard chatbot, it does not answer blindly.  
It first evaluates whether:
- the user is making an overly strong claim,
- the request lacks critical information,
- or the input is sufficient for deeper analysis.

The system is designed to be skeptical, structured, and practical.

---

## Features

- Detects overly absolute or weak claims
- Requests missing context before giving advice
- Routes valid requests to an LLM for structured analysis
- Returns JSON responses instead of free-form chat
- Includes graceful fallback when the LLM is unavailable

---

## Example behaviors

### Challenge mode
Input:

{
  "user_input": "Taking a loan is always a good idea"
}

Output:

{
  "status": "challenge",
  "claim": "Taking a loan is always a good idea",
  "why_weak": [
    "The statement is too absolute and lacks nuance.",
    "No supporting context or financial details are provided."
  ],
  "questions": [
    "What assumptions are you making?",
    "What factors (income, debt, risk) are you considering?"
  ]
}

Analysis

Input:
{
  "user_input": "My monthly income is 7000 zl, I want to take a 15000 zl loan for 12 months, I have no other debts. Should I do it?"
}
The request is routed to the LLM for structured analysis.