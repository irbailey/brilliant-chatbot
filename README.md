# Brilliant ChatBot

![version](https://img.shields.io/badge/version-0.1-blue)

A simple implementation of a chatbot based on the chatbot exercises on brilliant.org demonstrating
n-gram models for generating a response to a text prompt.

## Files

- Chatbot5.ipynb - A standalone Jupyter notebook implementation of the chatbot used for code development.
- ChatBot5.py - Main file.
- Bot.py - The Bot class.
- Brain.py - The BrainInterface abstract class and implementations.

## Setup
The chatbot currently assumes that there is a sub-directory named data containing 14 text files named bookx.txt where x runs from 1 to 14.

These can be obtained for example by downloading plain text versions of books from [Project Gutenberg](https://dev.gutenberg.org/)

## Execution / Usage
python ChatBot5.py TEXT

where TEXT is any 3-words separated by spaces, e.g. "How are you"






