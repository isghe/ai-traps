# ai-traps
A collection of reasoning traps and challenge problems for AI models.

## Origin

This project grew out of real experience: different AI models made mistakes in mathematical reasoning, in interpreting requirements and in predicting how a system would behave, sometimes defending wrong conclusions with great confidence. The traps were not contrived to make them fail: the errors came first, and they prompted this collection.

## Purpose

We are not trying to deceive AI models. We want to check whether they fall into cognitive traps of their own, or not: whether a model notices, without being told, a flaw or a subtlety that the question does not point out.

## How to test

Every test must start from a blank session: the model must not know in advance that there is a trap.

- Give it only the text of the problem, in a new conversation, without custom instructions, memory or project files, and with web search turned off.
- Do not give it access to this repository.
- Copy only the problem statement, including any code block. Omit the heading, images, alt text and links.

## Problems

1. Brachistochrone and parabola
   - [1.1 Equal heights](problems/brachistochrone-parabola.md)
   - [1.2 Different heights](problems/brachistochrone-parabola-different-heights.md)
2. Friction
   - [2.1 Viscous](problems/viscous-friction.md)
   - [2.2 Dry](problems/dry-friction.md)

## OpenTimestamps

Every local commit is timestamped with [OpenTimestamps](https://opentimestamps.org).
